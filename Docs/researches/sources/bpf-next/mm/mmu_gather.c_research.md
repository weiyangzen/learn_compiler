# Research: sources/bpf-next/mm/mmu_gather.c

Source group: `group-004011-d38a90c8496a`
Grouped report: `Docs/researches/groups/group-004011-d38a90c8496a_research.md`

## `sources/bpf-next/mm/mmu_gather.c`
- Purpose: batching infrastructure for deferred TLB flushes and deferred freeing of pages/page tables during unmap and page-table teardown.
- Important symbols/config: page batching via `tlb_next_batch()`, `__tlb_remove_folio_pages*()`, `tlb_batch_pages_flush()`; table batching via `tlb_remove_table()`, `tlb_table_flush()`; lifecycle via `tlb_gather_mmu()`, `tlb_gather_mmu_fullmm()`, `tlb_gather_mmu_vma()`, `tlb_finish_mmu()`.
- Key dependencies: arch TLB hooks in `asm/tlb.h`, encoded-page batching, rmap removal (`folio_remove_rmap_ptes()`), RCU/call_rcu freeing for page tables, nested-TLB-flush detection (`mm_tlb_flush_nested()`).
- Integration role: sits between unmap/page-table walkers and architecture TLB backends, ensuring page/table memory is freed only after the required invalidation/synchronization point.
- Risks: correctness depends on flush-before-free ordering, especially for software page-table walkers and delayed rmaps. Config combinations (`CONFIG_MMU_GATHER_NO_GATHER`, `*_TABLE_FREE`, `*_RCU_TABLE_FREE`, `CONFIG_PT_RECLAIM`) materially change freeing behavior.
- Study notes: read `tlb_finish_mmu()` as the summary of guarantees. Then inspect how `exit_mmap()` in `mmap.c` or protection/unmap code initialize and finalize `mmu_gather`.
