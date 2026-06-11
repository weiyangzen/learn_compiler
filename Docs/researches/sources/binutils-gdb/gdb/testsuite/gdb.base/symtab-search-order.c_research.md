# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/symtab-search-order.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/symtab-search-order.c`
Purpose: executable for symtab search-order tests. `main` calls `shlib_1_func()` and stores the result in `x` so the DSO is retained in the link. Study note: the return value itself is irrelevant; DSO presence is what matters.
