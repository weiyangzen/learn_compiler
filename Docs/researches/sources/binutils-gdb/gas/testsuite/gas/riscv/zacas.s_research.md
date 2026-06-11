# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zacas.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zacas.s`
Purpose: positive coverage for `amocas.{w,d,q}` with optional zero offset spelling and memory-order suffixes. RV64 gating controls quadword cases. Integration role is CAS extension support and syntax variants (`0(a0)` vs `(a0)`); study note: paired with the fail file for pair-register legality.
