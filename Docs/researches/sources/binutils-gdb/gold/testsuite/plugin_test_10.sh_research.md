# Research: sources/binutils-gdb/gold/testsuite/plugin_test_10.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_10.sh`
Purpose: checks common-symbol alignment after plugin/non-plugin interaction. It greps `plugin_test_10.sections` for a `.bss` alignment of `8`; integration is specifically about `c1`’s larger alignment from `plugin_common_test_2.c`. Study note: narrow regression scope.
