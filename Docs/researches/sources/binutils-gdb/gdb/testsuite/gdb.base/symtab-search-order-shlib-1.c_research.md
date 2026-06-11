# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/symtab-search-order-shlib-1.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/symtab-search-order-shlib-1.c`
Purpose: shared-library side of search-order tests. It defines private `static_global = 42` and exported `shlib_1_func()` returning it. Study note: contrasts with main-program/static symbols in other files to test precedence rules.
