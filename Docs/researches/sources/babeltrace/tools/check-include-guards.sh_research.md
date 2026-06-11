# Research: sources/babeltrace/tools/check-include-guards.sh

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/babeltrace/tools/check-include-guards.sh`
- Purpose: bulk driver for `check-include-guard.py` across selected `src` and `tests` headers.
- Important symbols/deps: `find ... -print0 | xargs -P "$(nproc)" ... tools/check-include-guard.py "$@"`; excludes vendored/generated/special-case headers.
- Integration/risk/study: parallelized repository-wide lint step; correctness depends on exclusion list staying aligned with files that intentionally do not follow the standard guard convention.
