# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/fp-f-insns-64.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-f-insns-64.s`
Purpose: RV64 single-precision FP sweep, adding long-integer conversions while retaining the CSR and arithmetic coverage. Integration role is XLEN-specific gating for F conversions and shared parser paths. Study note: compare directly to the RV32 sibling to see what is XLEN-sensitive.
