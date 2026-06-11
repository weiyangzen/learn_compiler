# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/fp-d-insns-64.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-d-insns-64.s`
Purpose: RV64 variant of the D-extension sweep, adding 64-bit integer conversions and `fmv.d.x / fmv.x.d`. Integration role is XLEN-sensitive operand support on top of the generic D tables. Risk is cross-wiring RV32/RV64 conversion availability or move encoding.
