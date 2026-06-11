# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/compare-enum-type-a.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/compare-enum-type-a.c`
First TU in an enum-type-comparison Python test. It includes shared enum declaration, defines global `enum e e1`, and returns `e1 + func()`. Depends on companion header and `compare-enum-type-b.c`. Integration role is providing one CU’s copy of the same enum type.
