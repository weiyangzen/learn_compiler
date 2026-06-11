# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-search.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-search.c`
Purpose: driver for solib search tests. `main` calls `lib1_func1()` to enter the cross-library chain, and local `break_here()` acts as the eventual breakpoint target. Study note: the executable just anchors the two DSOs.
