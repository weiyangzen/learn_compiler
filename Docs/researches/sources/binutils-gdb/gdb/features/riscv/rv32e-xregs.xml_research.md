# Research: sources/binutils-gdb/gdb/features/riscv/rv32e-xregs.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/riscv/rv32e-xregs.xml`
Declarative RV32E register schema with reduced GPR count and legacy numbering starting at zero. It is the XML source for the reduced-profile RISC-V integer register file. Study note: because absent registers are simply omitted, any generic code assuming 32 GPRs from the feature name would break.
