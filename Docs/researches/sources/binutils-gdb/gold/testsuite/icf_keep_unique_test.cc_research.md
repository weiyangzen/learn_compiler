# Research: sources/binutils-gdb/gold/testsuite/icf_keep_unique_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_keep_unique_test.cc`
Purpose: emits two identical functions for `--icf` plus `--keep-unique`. Important symbols are `kept_func`, `unique_func`, and `main`; integration is that identical code exists but `unique_func` must be kept distinct. Risk/study: no calls are needed because the test inspects symbol addresses, not runtime behavior.
