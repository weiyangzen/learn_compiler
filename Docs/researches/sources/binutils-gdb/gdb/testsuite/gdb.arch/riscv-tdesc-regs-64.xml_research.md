# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-regs-64.xml

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-regs-64.xml`
Purpose: 64-bit RISC-V tdesc variant for register-discovery tests on RV64. Key config adds 64-bit GPRs, a `union id="riscv_double"` for FPR typing, duplicated FP CSR registers, `unknown_csr`, and `dscratch`; integration role is validating RV64 register typing plus duplicate/unknown CSR behavior.
