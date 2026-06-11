# Research: sources/bpf-next/arch/arc/mm/tlb.c

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/mm/tlb.c`
Purpose: ARC MMU/TLB management for MMUv3 and MMUv4, including local/global flushes, TLB insertion/erase, update-on-fault, THP support, MMU capability decoding, and duplicate-entry recovery. Important symbols include per-CPU `asid_cache`, `mmuinfo`, `tlb_entry_{erase,insert}`, local/global flush functions, `create_tlb`, `update_mmu_cache_range`, THP helpers, `arc_mmu_mumbojumbo`, `arc_mmu_init`, and `do_tlb_overlap_fault`; configuration hinges on `CONFIG_ARC_MMU_V3`, `CONFIG_SMP`, `CONFIG_TRANSPARENT_HUGEPAGE`, and PAE40 support. Dependencies are AUX MMU registers, page-table flag encodings, ASID helpers, cache flush helpers, SMP IPIs, and swapper page directory state. Integration role: this is the slow-path TLB programming layer that complements the fast refill assembly in `tlbex.S`. Risks/study notes: several routines assume `current->active_mm == vma->vm_mm`, ASID state must stay synchronized with IRQs disabled, and duplicate-PD recovery exists because hardware/kernel inconsistency is treated as survivable rather than impossible.
