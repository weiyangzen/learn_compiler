# Research: sources/binutils-gdb/gdb/features/riscv/64bit-fpu.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/riscv/64bit-fpu.c`
Generated RV64 FPU builder. It defines union `riscv_double` to view each 64-bit FP register as either single or double, hard-resets numbering to `33`, and emits a 32-bit `fcsr` at `68`. Main risk is that the union models NaN-boxing/overlaid views only structurally; actual architectural interpretation still depends on higher-level RISC-V FP rules.
