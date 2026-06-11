# Research: sources/bpf-next/arch/riscv/include/asm/kasan.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kasan.h`
Defines KASAN shadow layout formulas for the RISC-V virtual address space and declares init hooks under `CONFIG_KASAN`. The core study note is how `KASAN_SHADOW_START/END/OFFSET` derive from `VA_BITS`, module space, and page-directory alignment.
