# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/unloadshr2.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unloadshr2.c`
Purpose: second unload-test shared library. It exports `shrfunc2(int)` returning `x * 100` at its own marked breakpoint. Study note: differing scale factor helps confirm the correct DSO is active after reload.
