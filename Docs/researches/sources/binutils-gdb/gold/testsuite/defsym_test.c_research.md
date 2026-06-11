# Research: sources/binutils-gdb/gold/testsuite/defsym_test.c

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/defsym_test.c`
Defines hidden `foo()` and calls undefined `bar()`, expecting `bar` to be created via `--defsym` from `foo`. The test is about copied symbol type/visibility rather than program behavior.
