# Research: sources/bpf-next/include/linux/pagewalk.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pagewalk.h`
Purpose: declares generic page-table walking interfaces for user, kernel, VMA, and page-cache walks. Key symbols are `enum page_walk_lock`, `struct mm_walk_ops`, `enum page_walk_action`, `struct mm_walk`, and the lighter `folio_walk_start()` / `folio_walk_end()` API with `struct folio_walk` and `FW_ZEROPAGE`. Dependencies are `mm.h` page table types plus VMA locking conventions; integration role is callback-driven traversal for mm inspection, page table modification, hugetlb handling, and optional PTE installation. Risks/study notes: callback contracts are subtle, especially for huge mappings, folded levels, and lock dropping/revalidation in `hugetlb_entry`; `install_pte` changes whether holes and `pte_entry` callbacks fire, so consumers must match the walk mode exactly.
