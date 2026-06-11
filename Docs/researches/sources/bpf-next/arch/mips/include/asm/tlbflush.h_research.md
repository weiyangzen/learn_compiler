# Research: sources/bpf-next/arch/mips/include/asm/tlbflush.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/tlbflush.h`
- Declares local and SMP-aware TLB flush APIs for page/range/mm/kernel invalidation.
- Integration role: on SMP it exposes real cross-CPU flush functions; on UP it aliases generic names to local flushes or `drop_mmu_context(mm)`.
- Study note: correctness depends on matching MM context invalidation semantics, especially the UP `flush_tlb_mm(mm)` shortcut.
