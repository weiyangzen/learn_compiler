# Research: sources/binutils-gdb/gdb/features/riscv/32bit-fpu.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/riscv/32bit-fpu.c`
Generated RV32 FPU builder. It deliberately resets `regnum` to `33` before emitting FP registers and to `68` before `fcsr`, enforcing legacy numbering independent of caller state. That hard reset is the main integration detail and risk: it assumes the integer feature occupied exactly `0`-`32`.
