# Research: sources/bpf-next/arch/xtensa/include/asm/cmpxchg.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/cmpxchg.h`
Purpose: compare-exchange and exchange primitives for Xtensa, again with exclusive, `S32C1I`, and IRQ-masked fallbacks.
Key pieces: `__cmpxchg_u32`, generic-size `arch_cmpxchg`, `arch_cmpxchg_local`, `xchg_u32`, and subword exchange through `xchg_small`.
Integration/risk/study: subword ops are synthesized via 32-bit cmpxchg loops, so alignment and endian bitfield placement matter.
