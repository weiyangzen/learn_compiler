# Research: sources/bpf-next/arch/powerpc/mm/book3s64/hash_tlb.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/hash_tlb.c`
Implements hash-MMU TLB batching and flush front-ends. `hpte_need_flush()` converts a PTE change into `(vpn, real_pte_t, psize, ssize)` batch entries or immediate `flush_hash_page()`, `__flush_tlb_pending()` drains the per-CPU batch, and helpers like `__flush_hash_table_range()` and `flush_hash_table_pmd_range()` invalidate hash entries while intentionally leaving Linux PTEs intact. Integration is with `DEFINE_PER_CPU(ppc64_tlb_batch)`, lazy MMU mode, and `hash_utils.c` flush primitives; risk is that batching spans only a single mm/page-size/segment-size tuple, so callers that change context mid-batch rely on the explicit flush-on-mismatch fallback.
