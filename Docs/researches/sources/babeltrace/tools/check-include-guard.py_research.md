# Research: sources/babeltrace/tools/check-include-guard.py

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/babeltrace/tools/check-include-guard.py`
- Purpose: repository hygiene tool to validate or rewrite header include guards to a canonical Babeltrace naming scheme.
- Important symbols/deps: `_make_expected_ig_name()` derives `BABELTRACE_*` from repo-relative paths; `_check_file()` regex-matches top/bottom guard structure and optionally rewrites; `_Oops` carries user-facing failures; `argparse` exposes `--fix`.
- Integration/risk/study: assumes a strict file layout and block-comment/header-guard formatting; regex-based rewriting is effective for house style but fragile on atypical headers.
