# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/ppc-longdouble.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/ppc-longdouble.c`
Purpose: long-double ABI visibility test on PowerPC. Globals `ld`, `float128`, and `ibm128` are assigned distinct values, and dummy function `test(long double)` exists solely so GCC emits the long-double `.gnu.attribute` metadata noted in the comment. Integration role is debugger/ABI detection around multiple long-double formats.
