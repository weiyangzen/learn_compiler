# Research: sources/bpf-next/include/linux/rmap.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rmap.h`
Purpose: public reverse-mapping interface for MM, covering anon-vma topology, folio mapcount accounting, rmap walk helpers, and unmap/migrate hooks. Important symbols: `struct anon_vma`, `struct anon_vma_chain`, `enum ttu_flags`, `rmap_t`, `struct page_vma_mapped_walk`, `struct rmap_walk_control`, plus many `folio_*_rmap*()` and `folio_try_*_anon_rmap*()` helpers.
Dependencies/integration: tightly coupled to `struct folio`, `vm_area_struct`, page-table levels, `mm_id`, TLB/unmap paths, hugepage support, GUP-fast barriers, and `mm/rmap.c`. Risks/study notes: heavy config splitting (`CONFIG_MMU`, `CONFIG_MM_ID`, THP, hugetlb); many helpers rely on exact lock/precondition contracts and mapcount invariants, so study comments around exclusivity, DMA pinning, and memory-ordering before using.
