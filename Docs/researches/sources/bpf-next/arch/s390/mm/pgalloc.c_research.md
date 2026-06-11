# Research: sources/bpf-next/arch/s390/mm/pgalloc.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/pgalloc.c`
- Purpose: allocation/free/upgrade of s390 page-table structures, including regular page tables, CRST tables, deferred THP PTE frees, and “base ASCE” construction without enhanced DAT.
- Important symbols: `crst_table_alloc_noprof()`, `crst_table_upgrade()`, `page_table_alloc_noprof()`, `pte_free_defer()`, `base_asce_alloc()`, `base_asce_free()`, and the recursive `base_*_walk()` family.
- Dependencies/config: generic pagetable allocation APIs, s390 ASCE layout, TLB flush hooks, page-state DAT marking, and `CONFIG_TRANSPARENT_HUGEPAGE`.
- Integration role: low-level allocator/backend for normal mm plus special-purpose I/O ASCE construction where enhanced DAT features must not appear.
- Risks: `crst_table_upgrade()` mutates live `mm->pgd`/ASCE state and then updates all CPUs with `on_each_cpu`; locking/order must remain exact. Base-ASCE paths intentionally bypass normal hugepage/EDAT optimizations.
- Study notes: base page tables use a dedicated slab cache and are only meant for I/O requests, never to be attached to a CPU.
