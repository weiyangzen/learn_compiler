# Research: sources/bpf-next/mm/rmap.c

Source group: `group-004015-8134a4f3a0f8`
Grouped report: `Docs/researches/groups/group-004015-8134a4f3a0f8_research.md`

## `sources/bpf-next/mm/rmap.c`
- Purpose: reverse-mapping core for anonymous and file-backed memory, plus unmap/migration/write-protect/cleaning operations built on top of rmap walks.
- Important symbols/config: anon-vma lifecycle (`anon_vma_alloc/free`, `__anon_vma_prepare()`, `anon_vma_clone()`, `anon_vma_fork()`, `unlink_anon_vmas()`), rmap walking (`rmap_walk()`, `rmap_walk_locked()`, `rmap_walk_anon()`, `rmap_walk_file()`), referenced/cleaning helpers (`folio_referenced()`, `folio_mkclean()`, `mapping_wrprotect_range()`), and unmap/migration engines (`try_to_unmap()`, `try_to_migrate()`).
- Dependencies: anon_vma interval trees, address_space interval tree, folio/mapcount accounting, MMU notifier ranges, TLB flushing, THP/hugetlb, migration entries, device-exclusive entries, memcg/LRU stats.
- Integration role: this is one of the central MM coordination layers. It ties physical folios back to VMAs and page tables so reclaim, migration, mlock, dirtying, fork/COW, and device memory handoff can operate correctly.
- Risks/study notes: concurrency rules are dense and critical. The long lock-order comment at the top is part of the design, not documentation fluff. Many helpers depend on subtle interactions between folio lock, anon_vma root lock, page-table lock, RCU, and MMU notifier ranges. Batched TLB flush support under `CONFIG_ARCH_WANT_BATCHED_UNMAP_TLB_FLUSH` materially changes unmap behavior and is easy to overlook.
