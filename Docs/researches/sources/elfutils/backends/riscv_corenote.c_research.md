# Research: sources/elfutils/backends/riscv_corenote.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/riscv_corenote.c`
Purpose: shared RV32/RV64 Linux core-note mapping. Important config: `BITS` controls `ULONG`/UID/GID sizes, `prstatus_regs` treats `pr_reg[0]` as PC and maps `x1..x31` after it, and `PRSTATUS_REGS_SIZE` is `32 * (BITS/8)`. Integration role: provides `linux-core-note.c` with RISC-V register layout for both classes. Risk is that FP register notes are not modeled here.
