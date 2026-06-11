# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/h-ext-32.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/h-ext-32.s`
Purpose: positive coverage for hypervisor extension instructions on RV32, including `hfence.*` and hypervisor loads/stores. Important symbols are the `hlv/hlvx/hsv` families and optional omitted operands on fence instructions. Dependencies are H-extension instruction tables and operand validators; risk is RV32/RV64 divergence, especially where word vs doubleword forms differ.
