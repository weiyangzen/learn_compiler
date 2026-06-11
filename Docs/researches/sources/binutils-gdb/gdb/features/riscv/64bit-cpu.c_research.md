# Research: sources/binutils-gdb/gdb/features/riscv/64bit-cpu.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/riscv/64bit-cpu.c`
Generated builder for RV64 integer registers. It mirrors the RV32 version but widens all integer and pointer registers to 64 bits. Integration is as the base feature for RV64 target descriptions; risk is minimal beyond preserving the expected register ordering.
