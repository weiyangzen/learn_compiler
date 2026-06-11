# Research: sources/bpf-next/arch/hexagon/include/asm/tlb.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/tlb.h`
Purpose: thin wrapper around generic TLB gather support. Dependencies/integration: includes `pagemap.h`, `tlbflush.h`, and `asm-generic/tlb.h`. Risks/study: actual invalidation behavior lives in `vm_tlb.c`/`tlbflush.h`.
