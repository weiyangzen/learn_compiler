# Research: sources/bpf-next/arch/riscv/include/asm/mmu.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/mmu.h`
Defines `mm_context_t`, ASID/version extraction helpers, and the `create_pgd_mapping()` prototype, with fields for VDSO, icache stale masks, FDPIC state, flags, and optional pointer-masking length. This is central process address-space state; study notes are the split between MMU and no-MMU builds and the per-mm icache-flush coordination fields under SMP.
