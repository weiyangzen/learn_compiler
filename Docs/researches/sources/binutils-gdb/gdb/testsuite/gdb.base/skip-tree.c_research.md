# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/skip-tree.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-tree.c`
Purpose: driver for tree-based skip tests. `main` increments `global_var`, calls `func1..4` with comments naming their intended file-tree locations, calls local `func5()`, increments again, and returns. Study note: sequencing makes it easy for the `.exp` test to confirm which calls were stepped into vs skipped.
