# caixa-csv-mirror

Mirrors the public per-state property lists that Caixa Econômica Federal publishes for automated download
(`https://venda-imoveis.caixa.gov.br/listaweb/Lista_imoveis_<UF>.csv`) as GitHub release assets.

It exists because Caixa's bot protection blocks the datacenter address of the host that runs
[property-filter](https://github.com/vinirib/property-filter).

Since 2026-11-28 Caixa also answers 403 to GitHub runners, so the download moved to the homelab
([homelab](https://github.com/vinirib/homelab), `k8s/platform/caixa-mirror`): a CronJob in OCI São Paulo fetches the
lists every 6 hours and force-pushes them as a single commit to the `incoming` branch, using a deploy key with write
access to this repository only. The push starts the workflow, which validates the files and replaces the assets of
the `latest` release. A failed or suspicious list never replaces the previous asset.

Files are served as downloaded (windows-1252, `;` separated):
`https://github.com/vinirib/caixa-csv-mirror/releases/download/latest/Lista_imoveis_SP.csv`

## Property details

Besides the list, the release has `details_<UF>.json`
(`https://github.com/vinirib/caixa-csv-mirror/releases/download/latest/details_SP.json`), keyed by property id.
It holds what only the Caixa detail page has: registration (matrícula) number and PDF, county, registry office,
municipal registration (inscrição imobiliária), edital, auction dates, auctioneer, payment options and expense rules.

`scripts/fetch_details.py` fetches only new, changed (price or sale modality) or stale (7 days) ids, one request per
second, with a cap per run, and reuses the previous JSON as cache. It identifies itself with the same user agent as the
list download. Any redirect, HTTP error or non-detail page stops the run and keeps what was collected: it does not try
to get past bot protection.

The workflow no longer runs it. From a GitHub runner the bot manager challenged the first detail request of every run
(one id stored per run), and those repeated challenged hits from runner addresses are the likely reason the list
itself started answering 403 there. `details_<UF>.json` in the release stays as last published. Refresh it by hand,
like the registration script below, and upload it with `gh release upload latest details_SP.json --clobber`.

## Being a light client

Caixa regenerates each list once a day (`Last-Modified` around 01:00 UTC). The bot manager (Radware, at the Azion
edge) decides per address and by behaviour, not by address type: an OCI São Paulo VM downloads fine, while GitHub
runners and, after a few manual retries in a row, a home connection get redirected to a challenge. So the homelab
job makes one request per state per day, does not retry, keeps the identifying user agent, and never tries to solve
or dodge a challenge. Avoid ad hoc downloads from the same address on top of it.

## Registration (matrícula) due diligence — local only

For each property Caixa publishes the registration certificate at `/editais/matricula/<UF>/<id>.pdf`.
`scripts/fetch_registry.py` reads it, runs OCR, splits the certificate into its acts (R.n registros and AV.n
averbações), classifies each one and reports the liens (penhora, indisponibilidade/CNIB, hipoteca, usufruto, ação)
that no later act has cancelled. It writes `registry_<UF>.json` keyed by property id, with per-property
`risk` (`ok` / `alerta` / `indeterminado`), `consolidated` and the open liens. The previous JSON is the cache, and it
fetches new, changed or stale ids first, one request per second, with a cap per run.

Unlike the CSV list, the matrícula PDFs sit behind the same Radware/ShieldSquare protection as the detail pages, so
they are **not** reachable from a datacenter IP — a GitHub runner is redirected at once. This script is therefore
**local only, run by hand now and then** from a residential connection; each run resumes from the cache and stops the
moment it is challenged.

Prerequisites: poppler (`pdftoppm`) and tesseract with Portuguese data.

```sh
# one-time
brew install poppler tesseract tesseract-lang        # macOS
# apt-get install poppler-utils tesseract-ocr tesseract-ocr-por   # Debian

# fetch the current list, then read a batch of matrículas
curl -sSL -A "caixa-csv-mirror/1.0 (github.com/vinirib/caixa-csv-mirror)" \
  -o Lista_imoveis_SP.csv \
  https://venda-imoveis.caixa.gov.br/listaweb/Lista_imoveis_SP.csv
# or reuse the mirror: curl -L -o Lista_imoveis_SP.csv https://github.com/vinirib/caixa-csv-mirror/releases/download/latest/Lista_imoveis_SP.csv

python3 scripts/fetch_registry.py Lista_imoveis_SP.csv registry_SP.json registry_SP.json
```

Since the bot manager tends to allow only about one fetch before it starts challenging, sweeping all of SP
is a slow trickle. To check just the properties you are actually looking at, pass their ids and the state;
the result is merged into `registry_<UF>.json` without touching the rest, and ids already read recently are
skipped, so re-running the same list resumes where a challenge cut it short:

```sh
python3 scripts/fetch_registry.py --uf SP --ids 1444421729441,1444408501866
# or: --ids "1444421729441 1444408501866"  (space-separated), --out other_file.json to pick the file
```

Add `--publish` to upload the written `registry_<UF>.json` to this mirror's `latest` release, where
property-filter reads it on its next refresh. It needs the GitHub CLI (`gh`) installed and authenticated,
and uses `--repo vinirib/caixa-csv-mirror` by default (override with `--repo`):

```sh
python3 scripts/fetch_registry.py --uf SP --ids 1444421729441 --publish
```

In sweep mode the cache and output are the same file, so each run picks up where the last stopped.

Defaults are deliberately gentle so a run is a small, slow batch that does not look like a burst: it reads
at most `MAX_FETCH` (default 40) matrículas, waiting `REQUEST_DELAY` (default 4.0s, jittered up to 1.6x)
between them. Raise them only if the site is letting you through. Other knobs: `MAX_SECONDS` (1800) and
`STALE_DAYS` (30).

Run the tests with `python3 -m unittest discover -s tests`.
