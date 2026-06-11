# Research: sources/binutils-gdb/gold/testsuite/common_test_2.c

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/common_test_2.c`
Executable-side file for common-symbol name conflict testing; it declares external `c1()` and calls it from `fn()`. The integration role is to create a reference that may resolve against a versioned shared-library symbol with the same base name as a common symbol.
