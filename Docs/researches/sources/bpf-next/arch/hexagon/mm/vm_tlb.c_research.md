# Research: sources/bpf-next/arch/hexagon/mm/vm_tlb.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/mm/vm_tlb.c`
Purpose: VM-backed TLB invalidation implementation. Key items: `flush_tlb_range/page/mm/kernel_range/one` and `tlb_flush_all()` all reduce to `__vmclrmap()`, usually only if the target `mm` matches `current->active_mm`. Dependencies/integration: backs `tlbflush.h` declarations and generic MM invalidation paths. Risks/study: design assumes one active map/TLB view at a time even with SMP threads sharing an MMU.
