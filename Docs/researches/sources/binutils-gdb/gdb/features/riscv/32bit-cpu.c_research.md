# Research: sources/binutils-gdb/gdb/features/riscv/32bit-cpu.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/riscv/32bit-cpu.c`
Generated builder for the RV32 integer register file. It emits the standard RISC-V ABI names in architectural order plus `pc`, using sequential `regnum++`. Integration relies on being composed with optional FPU/features; risk is that although the XML says register numbers are hard-coded for compatibility, this function depends on caller-supplied initial `regnum`, so the caller must start at zero.
