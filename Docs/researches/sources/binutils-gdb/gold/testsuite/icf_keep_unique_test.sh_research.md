# Research: sources/binutils-gdb/gold/testsuite/icf_keep_unique_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_keep_unique_test.sh`
Purpose: verifies `--keep-unique` defeated folding. `check()` extracts addresses of `kept_func` and `unique_func` from `icf_keep_unique_test.stdout` and fails if equal; integration is symbol-table postprocessing. Risk/study: assumes unique one-line symbol matches and no duplicate grep hits.
