# Research: sources/bpf-next/mm/madvise.c

Source group: `group-004004-6f1d19efd38f`
Grouped report: `Docs/researches/groups/group-004004-6f1d19efd38f_research.md`

## `sources/bpf-next/mm/madvise.c`

- Purpose: Implements `madvise(2)`, `process_madvise(2)`, and anonymous-VMA naming support, routing many advice modes into MM operations over one or more VMAs.
- Main control structure: `struct madvise_behavior` carries `mm`, target behavior, lock mode, TLB gather state, anon-name state, current VMA/range, and whether a path dropped `mmap_lock`. `madvise_walk_vmas()` is the central dispatcher across VMA segments.
- Locking model: `get_lock_mode()` selects `MADVISE_NO_LOCK`, mmap read/write, or per-VMA read locking depending on behavior. `try_vma_read_lock()` opportunistically avoids full `mmap_lock` for certain non-mutating per-VMA operations. TLB batching is only enabled for `MADV_DONTNEED`, `MADV_DONTNEED_LOCKED`, and `MADV_FREE`.
- Behavior handlers: `madvise_willneed()` triggers swapin or filesystem fadvise; `madvise_cold()`/`madvise_pageout()` walk PTEs and deactivate or reclaim folios; `madvise_dontneed_free()` handles zapping/lazyfree; `madvise_populate()` prefaults; `madvise_remove()` punches file holes; guard-page support uses PTE markers; VMA-flag behaviors funnel through `madvise_update_vma()`. KSM and THP integrate via `ksm_madvise()` and `hugepage_madvise()`.
- Important configuration/conditionals: features are gated by `CONFIG_SWAP`, `CONFIG_ANON_VMA_NAME`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_MEMORY_FAILURE`, and `CONFIG_64BIT` for sealing restrictions. Special internal behavior `__MADV_SET_ANON_VMA_NAME` is used by `set_anon_vma_name()`.
- Dependencies: touches nearly every major MM component: page-table walkers, reclaim/LRU, MMU notifiers, userfaultfd, KSM, THP, shmem, swap, DAX, fallocate/fadvise, mempolicy, hwpoison, and pidfd/mm access for remote advice.
- Integration role: this is the syscall boundary translating userspace advice into precise VMA/page-table transformations and reclaim signals, including remote-process advice validation in `process_madvise()`.
- Risks: many handlers intentionally drop and reacquire locks (`mark_mmap_lock_dropped()`), so VMA pointers/ranges may need revalidation. Guard-page install retries (`MAX_MADVISE_GUARD_RETRIES`) expose races with faults/THP collapse. Behavior legality is highly VMA-dependent, especially for sealed mappings, hugetlb, userfaultfd, and private-vs-shared file mappings.
- Study notes: read `madvise_vma_behavior()`, `madvise_walk_vmas()`, and `get_lock_mode()` first. Then study specific behavior helpers of interest. The file is a dispatcher plus a handful of page-table walkers for reclaim/lazyfree/guard-page operations.
