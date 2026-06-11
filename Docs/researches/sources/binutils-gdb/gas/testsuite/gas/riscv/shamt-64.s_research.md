# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/shamt-64.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/shamt-64.s`
Purpose: RV64 shift-immediate boundary test, extending RV32 coverage with `*iw` forms. Dependencies are XLEN-specific shamt width checks plus compressed-mode interaction. Risk is confusion between 6-bit RV64 shifts and 5-bit `w`-form shifts.
