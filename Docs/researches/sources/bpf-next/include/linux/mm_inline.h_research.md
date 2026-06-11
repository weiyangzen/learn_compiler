# Research: sources/bpf-next/include/linux/mm_inline.h

Source group: `group-003786-b4fa12b933ec`
Grouped report: `Docs/researches/groups/group-003786-b4fa12b933ec_research.md`

## `sources/bpf-next/include/linux/mm_inline.h`
- Purpose: performance-sensitive MM inline helpers kept separate from `mm.h`, mainly around LRU handling, anon-vma names, TLB flush pending state, userfaultfd marker copying, and contiguous-page detection.
- Important symbols/configuration: `folio_is_file_lru()`, `update_lru_size()`, `folio_lru_list()`, the `CONFIG_LRU_GEN` block with generation/tier/ref helpers and add/del operations, anon-vma-name ref helpers under `CONFIG_ANON_VMA_NAME`, `init/inc/dec/mm_tlb_flush_pending()`, `copy_pte_marker()`, `pte_install_uffd_wp_if_needed()`, `vma_has_recency()`, and `num_pages_contiguous()`.
- Dependencies: includes `huge_mm.h`, `swap.h`, `userfaultfd_k.h`, `leafops.h`, and MM core types. Much of it assumes folio flags, memcg, lruvec, and pte-marker infrastructure from elsewhere.
- Integration role: supplies hot-path helpers for reclaim/LRU accounting, multi-gen LRU state transitions, VMA metadata lifetime, TLB-flush coordination around PTE updates, and UFFD marker propagation during page-table copying/zapping.
- Risks: heavily concurrency-sensitive. Comments around `tlb_flush_pending` are part of the correctness argument and should be treated as required semantics, not commentary. `CONFIG_LRU_GEN` changes both data placement and list-accounting behavior. `pte_install_uffd_wp_if_needed()` must only run with the exact preconditions stated.
- Study notes: the most valuable parts are the lock/order comments and the LRU-gen state machine. `num_pages_contiguous()` is a small but telling helper: “contiguous PFNs” and “contiguous `struct page` pointers” are not always equivalent across configurations.
