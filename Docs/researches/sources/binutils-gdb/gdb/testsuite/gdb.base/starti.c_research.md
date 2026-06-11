# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/starti.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/starti.c`
Purpose: `starti` fixture with a constructor. Global `x` is set in `ctor()` marked `__attribute__((constructor))`, then `main()` returns `0`. Study note: constructor execution before `main` is the critical aspect for instruction-level startup tests.
