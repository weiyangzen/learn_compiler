# Research: sources/bpf-next/include/linux/mm_types.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mm_types.h`
- Purpose: central Linux MM type/layout header for physical pages, folios, page-table descriptors, VMAs, `mm_struct`, fault/result flags, and helper accessors. This is layout-critical infrastructure.
- Important symbols/config:
  - `struct page` is the per-physical-page descriptor with heavy union overlaying for page cache, page_pool, compound/tail, ZONE_DEVICE, and `rcu_head`. `_struct_page_alignment` is config-sensitive via `CONFIG_HAVE_ALIGNED_STRUCT_PAGE`.
  - Encoded pointer helpers: `struct encoded_page`, `encode_page()`, `encoded_page_ptr()`, `encode_nr_pages()` pack metadata into low pointer bits for MMU gather/TLB teardown flows.
  - `struct folio` overlays multiple `struct page` instances; `FOLIO_MATCH` `static_assert`s enforce ABI/layout equivalence between `page` and `folio`.
  - `struct ptdesc` overlays `struct page` for page-table pages; `TABLE_MATCH` `static_assert`s and `_Generic` casts (`ptdesc_page`, `page_ptdesc`) protect aliasing assumptions.
  - `struct vm_area_struct` captures VMA metadata including `vm_mm`, `vm_page_prot`, transitional `vm_flags`/`vma_flags_t`, anon/file linkage, optional per-VMA locking state, and optional userfaultfd/PFNMAP tracking state.
  - `struct mm_struct` is the process address-space root: maple tree `mm_mt`, `mmap_lock`, page-table/accounting counters, `mm_users/mm_count`, address bounds, `rss_stat`, notifier hooks, NUMA/KSM/LRU-gen state, optional `mm_id`, and a dynamic tail `flexible_array` for cpumasks/CID state.
  - Flag/result definitions are here too: `vm_fault_t`/`enum vm_fault_reason`, `enum fault_flag`, `FOLL_*`, and `MMF_*` mm flags.
- Dependencies/integration:
  - Pulls in many core primitives: rbtree/maple tree, rwsems, RCU, per-cpu counters, bitmap helpers, page-flag layout, and `asm/mmu.h`.
  - Consumers include page allocator, rmap, fault handlers, mmap code, TLB/MMU gather, memcg, KSM, NUMA balancing, uprobes, hugetlb, LRU generation, and MMU notifiers.
- Risks:
  - Any field reorder/size change is high risk because multiple structs intentionally alias each other and are guarded only by `static_assert`s plus config-dependent layouts.
  - Low-bit pointer encoding assumes page alignment; misuse of `ENCODED_PAGE_BITS` or page alignment changes can silently corrupt metadata.
  - Transitional dual representations (`vm_flags` vs `vma_flags_t`, `folio` vs `page`) make partial migrations easy to get wrong.
  - `flexible_array` layout for `mm_cpumask`, `mm_cpus_allowed`, and CID storage is pointer-arithmetic based, so offset changes are fragile.
- Study notes:
  - Read this as a contract header, not just type definitions.
  - Follow config guards closely: `CONFIG_PER_VMA_LOCK`, `CONFIG_MEMCG`, `CONFIG_NUMA_BALANCING`, `CONFIG_MM_ID`, `CONFIG_SCHED_MM_CID`, `CONFIG_LRU_GEN_WALKS_MMU` materially change semantics and layout.
  - The `vm_area_desc`/`mmap_action` types are notable newer abstractions for driver-controlled mmap preparation.
