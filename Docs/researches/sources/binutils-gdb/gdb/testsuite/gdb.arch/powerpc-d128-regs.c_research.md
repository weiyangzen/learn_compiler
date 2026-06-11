# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc-d128-regs.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc-d128-regs.c`
Purpose: decimal128 pseudo-register smoke test. `main` initializes `_Decimal128 d128` and returns; the act of materializing the type is enough for GDB register/value tests. Dependency is compiler support for decimal floating types.
