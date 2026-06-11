# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-fcsr-64.xml

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-fcsr-64.xml`
Purpose: 64-bit RISC-V target description with double-capable FP register unions and a single 32-bit `fcsr`. Important configuration is the `riscv_double` union used as the type for all FP regs. Integration role is checking GDB’s handling of 64-bit FP regs plus standalone `fcsr`.
