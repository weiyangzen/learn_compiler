# Research: sources/binutils-gdb/gold/testsuite/plugin_test_start_lib.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_start_lib.sh`
Purpose: verifies plugin behavior inside `--start-lib`. It expects claim-hook calls for `plugin_start_lib_test.o` and `plugin_start_lib_test_2.syms`, an added-symbol count of `1`, `all symbols read hook called`, `no symbols`, and cleanup; integration is a harness around `plugin_test.c`. Study note: “no symbols” refers to post-resolution reporting, not initial addition.
