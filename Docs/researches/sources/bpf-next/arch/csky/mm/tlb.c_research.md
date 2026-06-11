# Research: sources/bpf-next/arch/csky/mm/tlb.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/mm/tlb.c`
Implements all TLB flush variants for C-SKY, accounting for the fact that one TLB entry covers two pages. It uses `tlbi.*` instructions when present or explicit probe/invalidate sequences otherwise, with extra ASID juggling to invalidate micro-TLBs on older hardware. Integration is page-table mutation and context switch; risk is hardware-specific invalidation semantics and correct alignment to `TLB_ENTRY_SIZE`.
