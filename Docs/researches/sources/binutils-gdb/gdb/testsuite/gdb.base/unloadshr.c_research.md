# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/unloadshr.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unloadshr.c`
Purpose: first unload-test shared library. It exports `shrfunc1(int)` returning `x * 10` at a marked breakpoint. Study note: simple arithmetic makes it easy to distinguish from the second DSO.
