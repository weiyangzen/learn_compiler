# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/skip-tree-1.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-tree-1.c`
Purpose: one of several translation units used to test file-tree-based skip rules. It defines static volatile `global_var_1` and `func1()` that increments it, keeping the function non-empty. Study note: path placement, not code complexity, is the key property.
