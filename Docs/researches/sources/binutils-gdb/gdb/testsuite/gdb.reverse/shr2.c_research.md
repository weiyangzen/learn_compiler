# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/shr2.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/shr2.c`
Implements exported `shr2(int)` and local `shr2_local(int)`, both doubling input, with `shr2` storing through local `y`. `shr2` is the symbol intended for cross-module reverse stepping and return-value inspection.
