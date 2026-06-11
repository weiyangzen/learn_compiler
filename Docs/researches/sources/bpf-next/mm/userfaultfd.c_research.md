# Research: sources/bpf-next/mm/userfaultfd.c

Source group: `group-004020-e47d0b5e8dfb`
Grouped report: `Docs/researches/groups/group-004020-e47d0b5e8dfb_research.md`

## `sources/bpf-next/mm/userfaultfd.c`
- Purpose: core implementation of userfaultfd MM operations: atomic page fill (`UFFDIO_COPY`, `ZEROPAGE`, `CONTINUE`, `POISON`), write-protect toggling, page moving, and VMA registration/release logic.
- Important symbols: `mfill_state` carries per-operation state; `mfill_get_vma()` / `mfill_put_vma()` manage VMA and `map_changing_lock`; `mfill_establish_pmd()` and `mfill_atomic_install_pte()` build/install page tables; `mfill_atomic_*()` fan out by mode; `move_pages()` and helpers (`move_pages_ptes`, `move_swap_pte`, `move_present_ptes`) implement zero-copy anonymous remap.
- Configuration and locking: `CONFIG_PER_VMA_LOCK` switches between per-VMA read locking and mmap-lock fallback; `CONFIG_HUGETLB_PAGE` and `CONFIG_TRANSPARENT_HUGEPAGE` select hugepage-specific paths. Lock choreography is dense: mmap/per-VMA locks, `ctx->map_changing_lock`, PTLs, hugetlb fault mutexes, folio locks, and MMU notifier invalidation around page moves.
- Dependencies/integration: depends on `vm_uffd_ops` supplied by anonymous memory or `vma->vm_ops->uffd_ops`; uses folio/rmap/pagecache helpers, swap cache logic, TLB/MMU cache update paths, and VMA modification helpers such as `vma_modify_flags_uffd()`. This file is the bridge between userfaultfd ioctls and low-level PTE/PMD manipulation.
- Risks: retry-driven control flow is pervasive (`-EAGAIN`, `-EEXIST`, `-ENOENT`), so callers must handle partial progress. Deadlock avoidance is explicit in `mfill_copy_folio_locked()` by disabling pagefaults and falling back to a retry path with locks dropped. Move logic is correctness-sensitive around huge PMDs, swap-cache races, large folio splitting, DMA-pinned folios, and exclusive-anon requirements.
- Study notes: read in layers: `mfill_atomic()` flow first, then `move_pages()` flow, then registration helpers (`userfaultfd_register_range`, `userfaultfd_clear_vma`, `userfaultfd_release_all`). The visible API surface here is substantially larger than the actual exported wrappers at the bottom.
