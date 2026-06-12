# Research: sources/flex/po/update_linguas.sh

## Purpose
This maintenance script refreshes flex translation files from the Translation Project, updates `LINGUAS` when new `.po` files appear, then regenerates and rebuilds localization artifacts before release.

## Important APIs/data structures
- Uses `rsync` from `translationproject.org::tp/latest/flex/`.
- Detects untracked `.po` files with `git status --porcelain`.
- Rewrites `LINGUAS` from sorted `.po` filenames when needed.

## Control flow
- Changes into the `po/` directory containing the script.
- Synchronizes translation files from the upstream translation service.
- If new PO files are present, rewrites `LINGUAS`.
- Runs `make update-po`, touches `.po` files to keep timestamps newer than the POT, then runs `make`.

## Dependencies
- Depends on git, rsync, make, and the Translation Project endpoint.

## Integration points
- Supports release engineering and localization maintenance rather than normal developer builds.
- Interacts with gettext infrastructure configured by `configure.ac`.

## Risks
- Relies on network availability and the Translation Project path staying stable.
- `git status --porcelain *.po` assumes shell expansion and repository state behave as expected.

## Test/build signals
- The script’s timestamp normalization step shows the localization build has ordering or freshness sensitivities the maintainers intentionally manage.
