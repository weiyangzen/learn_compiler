# Research: sources/bpf-next/arch/sparc/include/asm/tlb_64.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/tlb_64.h`
Purpose: sparc64 TLB gather support. It declares SMP/global pending-flush helpers, maps `do_flush_tlb_mm()`, defines `tlb_flush()` as `flush_tlb_pending()`, and explicitly states that hardware TLB fill does not require table invalidation on page-table-page free (`tlb_needs_table_invalidate() == false` under RCU table free). Integration is with generic MM teardown; risk is batching correctness and SMP pending-flush synchronization.
