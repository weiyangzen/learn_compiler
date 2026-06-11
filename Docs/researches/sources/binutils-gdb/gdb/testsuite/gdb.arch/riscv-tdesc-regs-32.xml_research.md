# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-regs-32.xml

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-regs-32.xml`
Purpose: richer 32-bit RISC-V tdesc that exercises register-name handling beyond plain loading. Important details are duplicated `fflags`/`frm`/`fcsr` across FPU and CSR features, an `unknown_csr`, and legacy `dscratch` that GDB must not rename; risk is name dedup/alias logic rather than XML syntax.
