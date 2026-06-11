# Research: sources/binutils-gdb/sim/testsuite/common/bits-gen.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/common/bits-gen.c`
Generator program that emits C source testing bit macros (`BIT*`, `MASK*`, enums, rotation, sign-extension cases) based on CLI args `<nr-bits> <msb> <byte-order>`. Its integration role is code generation for the `bits32m*`/`bits64m*` test executables in `local.mk`; the main study point is that it prints source, not results, so downstream concatenation with `bits-tst.c` is part of the design.
