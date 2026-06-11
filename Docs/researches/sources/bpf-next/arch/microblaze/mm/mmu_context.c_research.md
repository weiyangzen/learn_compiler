# Research: sources/bpf-next/arch/microblaze/mm/mmu_context.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/microblaze/mm/mmu_context.c`
Defines MMU context tracking globals and initialization: `next_mmu_context`, `context_map[]`, `nr_free_contexts`, `context_mm[]`, plus `mmu_context_init()` and `steal_context()`.

Purpose is ASID/context allocation bookkeeping, reserving context 0 for the kernel and reclaiming contexts by flushing and destroying an existing `mm`. Dependencies are `flush_tlb_mm()` and `destroy_context()` from the MMU/TLB code. Risk: replacement is explicitly non-LRU and effectively round-robin, so context churn can cause avoidable TLB flushes under load.
