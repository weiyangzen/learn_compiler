# Research: sources/bpf-next/arch/sparc/include/asm/pgalloc_64.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/pgalloc_64.h`
Purpose: sparc64 page-table allocation API backed mostly by `pgtable_cache` slab objects. It defines alloc/free for `pgd/pud/pmd`, external `pte_*` helpers, deferred freeing (`pte_free_defer`), and SMP-aware TLB-gather table-freeing that tags “page vs table” in bit 0 of a pointer. Integration is with generic MM and `mmu_gather`; risk is subtle pointer tagging and deferred free paths, especially in SMP teardown.
