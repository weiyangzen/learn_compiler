## `sources/bpf-next/mm/mmap.c`
- Purpose: core VMA lifecycle and user mapping entrypoints for `brk`, `mmap`, `munmap`, special mappings, address selection, stack growth, `dup_mmap()`, and `exit_mmap()`. This is the main glue between syscall-facing VM policy and lower-level VMA/page-table helpers.
- Important symbols/config: `do_mmap()`, `ksys_mmap_pgoff()`, `__get_unmapped_area()`, `generic_get_unmapped_area[_topdown]()`, `find_vma*()`, `expand_stack*()`, `exit_mmap()`, `dup_mmap()`, `_install_special_mapping()`. Tunables include `ignore_rlimit_data`, `stack_guard_gap`, `sysctl_max_map_count`, `sysctl_legacy_va_layout`, `mmap_rnd_bits`, `mmap_rnd_compat_bits`.
- Key dependencies: `mmap_lock`; Maple Tree VMA storage (`mm->mm_mt`, `mt_find`, VMA iterators); security hooks (`security_mmap_addr`, `security_vm_enough_memory_mm`); userfaultfd unmap tracking; hugetlb/shmem helpers; MMU notifier release; perf/KSM/khugepaged hooks; arch hooks like `arch_mmap_check()`, `arch_get_mmap_base/end()`.
- Integration role: validates mapping parameters, derives `vm_flags`, chooses address placement, enforces RLIMIT/overcommit/locking policy, hands actual install/remove work to helpers like `mmap_region()`, `do_vmi_munmap()`, `do_brk_flags()`, `free_pgtables()`. `exit_mmap()` and `dup_mmap()` are process teardown/fork critical paths.
- Risks: many lock-transition paths (`mmap_write_unlock` before populate/userfaultfd completion), subtle accounting (`VM_ACCOUNT`, `locked_vm`, `total_vm`), MAP flag semantics (`MAP_SHARED_VALIDATE`, `MAP_FIXED_NOREPLACE`, `MAP_DROPPABLE`), and VMA invalidation after merge/split. `dup_mmap()` has partial-failure cleanup that must stay in sync with Maple Tree duplication.
- Study notes: follow the control flow `SYSCALL_DEFINE6(mmap_pgoff)` -> `ksys_mmap_pgoff()` -> `vm_mmap_pgoff()`/`do_mmap()` -> `mmap_region()`. For teardown, compare `exit_mmap()` ordering with `mmu_notifier_release()`, `unmap_vmas()`, `free_pgtables()`, and VMA destruction.

## `sources/bpf-next/mm/mmap_lock.c`
- Purpose: tracing and advanced locking around `mmap_lock`, especially per-VMA read/write locking under RCU and careful fault-time VMA lookup/stack expansion.
- Important symbols/config: trace wrappers under `CONFIG_TRACING`; per-VMA lock machinery under `CONFIG_PER_VMA_LOCK` (`__vma_start_write()`, `lock_vma_under_rcu()`, `lock_next_vma()`); fault helper under `CONFIG_LOCK_MM_AND_FIND_VMA` (`lock_mm_and_find_vma()`).
- Key dependencies: `vm_refcnt`/`vm_lock_seq` protocol, `mm->mm_lock_seq`, `rcuwait`, Maple Tree iterators, `mmap_lock_speculate_try_begin()/retry()`, lockdep helpers, exception tables for kernel faults.
- Integration role: enables fast speculative VMA reads without taking full `mmap_lock`, while preserving correctness when writers exclude readers. `lock_mm_and_find_vma()` is the page-fault-facing helper that upgrades to write lock if stack growth is needed.
- Risks: detached-VMA handling is subtle (`-EAGAIN` retry paths, `vm_mm` instability, `mmgrab/mmdrop` workaround); sequence checks can intentionally produce false negatives/positives for performance, so fallback paths must remain correct.
- Study notes: understand the state machine around `VM_REFCNT_EXCLUDE_READERS_FLAG` first, then read `vma_start_read()` and `lock_vma_under_rcu()`. The comments explain the required memory-ordering guarantees better than the code alone.

## `sources/bpf-next/mm/mmu_gather.c`
- Purpose: batching infrastructure for deferred TLB flushes and deferred freeing of pages/page tables during unmap and page-table teardown.
- Important symbols/config: page batching via `tlb_next_batch()`, `__tlb_remove_folio_pages*()`, `tlb_batch_pages_flush()`; table batching via `tlb_remove_table()`, `tlb_table_flush()`; lifecycle via `tlb_gather_mmu()`, `tlb_gather_mmu_fullmm()`, `tlb_gather_mmu_vma()`, `tlb_finish_mmu()`.
- Key dependencies: arch TLB hooks in `asm/tlb.h`, encoded-page batching, rmap removal (`folio_remove_rmap_ptes()`), RCU/call_rcu freeing for page tables, nested-TLB-flush detection (`mm_tlb_flush_nested()`).
- Integration role: sits between unmap/page-table walkers and architecture TLB backends, ensuring page/table memory is freed only after the required invalidation/synchronization point.
- Risks: correctness depends on flush-before-free ordering, especially for software page-table walkers and delayed rmaps. Config combinations (`CONFIG_MMU_GATHER_NO_GATHER`, `*_TABLE_FREE`, `*_RCU_TABLE_FREE`, `CONFIG_PT_RECLAIM`) materially change freeing behavior.
- Study notes: read `tlb_finish_mmu()` as the summary of guarantees. Then inspect how `exit_mmap()` in `mmap.c` or protection/unmap code initialize and finalize `mmu_gather`.

## `sources/bpf-next/mm/mmu_notifier.c`
- Purpose: global MMU notifier and interval-notifier implementation for external subsystems that mirror or react to MM mappings.
- Important symbols/config: `mmu_notifier_subscriptions`; invalidate flow `__mmu_notifier_invalidate_range_start()/end()`; registration APIs `mmu_notifier_register()`, `mmu_notifier_get_locked()`, `mmu_notifier_put()`, `mmu_notifier_unregister()`; interval APIs `mmu_interval_notifier_insert*()`, `mmu_interval_read_begin()`, `mmu_interval_notifier_remove()`.
- Key dependencies: global `srcu`; per-mm subscription storage on `mm->notifier_subscriptions`; interval tree for range subscriptions; `mm_take_all_locks()` serialization; waitqueue/deferred list for interval-tree updates during invalidation.
- Integration role: provides two parallel notification models: hlist-based full-mm/range callbacks and interval-tree-based collision/retry tracking. `exit_mmap()` calls `mmu_notifier_release()` before freeing mappings.
- Risks: concurrency model is complex by design. `invalidate_seq` has odd/even semantics; interval insertion/removal can be deferred while invalidation is active; unregister/release ordering relies on SRCU plus `mm_count/mm_users` lifetimes. Misusing blockable vs non-blockable invalidate callbacks can cause `-EAGAIN` paths.
- Study notes: the long comment above `mn_itree_is_invalidating()` is the core design note. Then follow one path end-to-end: register -> invalidate start/end -> remove. Distinguish notifier refcounting (`users`) from mm lifetime pins (`mmgrab/mmdrop`).

## `sources/bpf-next/mm/mmzone.c`
- Purpose: small zone/node iteration helpers plus `lruvec` initialization and NUMA-balancing folio cpupid exchange.
- Important symbols/config: `first_online_pgdat()`, `next_online_pgdat()`, `next_zone()`, `__next_zones_zonelist()`, `lruvec_init()`, `folio_xchg_last_cpupid()` under `CONFIG_NUMA_BALANCING && !LAST_CPUPID_NOT_IN_PAGE_FLAGS`.
- Key dependencies: node/zone topology macros, zonelist helpers, zswap/lru_gen init, page-flag bitfields for `LAST_CPUPID`.
- Integration role: utility layer used broadly by allocator and reclaim code; `lruvec_init()` establishes per-node/per-memcg reclaim structures.
- Risks: low algorithmic complexity here, but `folio_xchg_last_cpupid()` is lockless bitfield manipulation on page flags, so flag layout assumptions matter.
- Study notes: this file is mostly foundational helpers, not policy. The notable behavior is that `LRU_UNEVICTABLE` list head is deliberately poisoned after size accounting init.

## `sources/bpf-next/mm/mprotect.c`
- Purpose: protection-change machinery for `mprotect`, `pkey_mprotect`, and related page-table permission rewrites, including hugepage, uffd-wp, soft-dirty, and NUMA-protection cases.
- Important symbols/config: `change_protection()`, `change_protection_range()`, `change_pte_range()`, `change_present_ptes()`, `mprotect_fixup()`, `do_mprotect_pkey()`. Pkey syscalls are gated by `CONFIG_ARCH_HAS_PKEYS`; NUMA behavior by `CONFIG_NUMA_BALANCING`.
- Key dependencies: `mmu_gather`, MMU notifiers, pagewalk, huge PMD/PUD split/change helpers, `vma_modify_flags()`, `vma_set_page_prot()`, userfaultfd marker support, KSM/perf/security hooks, arch pkey/protection validation.
- Integration role: updates VMA metadata first, then walks page tables to apply matching PTE/PMD/PUD protection changes while issuing notifier invalidations and batched TLB flushes. It bridges VMA flags and actual hardware-visible protections.
- Risks: the writable-upgrade optimization is subtle, especially for anonymous large folios and shared dirty mappings. Marker population/splitting for uffd-wp can force lower-level page tables. Accounting changes around `VM_ACCOUNT` and writable private mappings are easy to break.
- Study notes: separate the problem into two layers: `do_mprotect_pkey()`/`mprotect_fixup()` for VMA semantics, then `change_*_range()` for page-table edits. The batching helpers around large folios are worth reading slowly.

## `sources/bpf-next/mm/mremap.c`
- Purpose: implementation of `mremap`, including resize-in-place, move-to-new-address, multi-VMA move handling, page-table moves, hugetlb alignment, and userfaultfd interaction.
- Important symbols/config: `struct vma_remap_struct`; `do_mremap()`, `mremap_to()`, `mremap_at()`, `expand_vma()`, `shrink_vma()`, `move_vma()`, `move_page_tables()`, `move_ptes()`. Fast higher-level moves depend on `CONFIG_HAVE_MOVE_PMD/PUD` and THP/PUD support.
- Key dependencies: `mmap_lock`, VMA split/merge helpers, MMU notifiers, rmap locks, pagetable alloc/walk helpers, hugetlb support, KSM, security/accounting, userfaultfd prep/completion.
- Integration role: orchestrates policy validation and then either changes VMA bounds in place or clones/moves VMA metadata plus page tables. It is one of the most integration-heavy VM syscalls because it touches accounting, locking, TLB, notifier, uffd, and rmap concerns together.
- Risks: many recovery paths. `copy_vma_and_data()` can partially move page tables and then revert on error; source/destination VMA invalidation is common after split/merge/unmap; map-count headroom is pre-checked because intermediate splits can temporarily increase VMA count. Multi-VMA move only works for mappings whose placement semantics are safe.
- Study notes: start with `struct vma_remap_struct` and `check_mremap_params()/check_prep_vma()`. Then trace two cases separately: shrink-only and move-with-page-table-copy. `move_page_tables()` is the page-table-focused hot path.

## `sources/bpf-next/mm/mseal.c`
- Purpose: `mseal()` syscall implementation that marks a contiguous mapped range as sealed against later destructive VMA metadata changes.
- Important symbols/config: `range_contains_unmapped()`, `mseal_apply()`, `do_mseal()`. No feature gating is visible in this file; sealing is represented by `VMA_SEALED_BIT`.
- Key dependencies: VMA iteration and modification (`vma_modify_flags()`), `mmap_write_lock`, `untagged_addr()`, VMA write-start helpers.
- Integration role: purely VMA-metadata level. It validates that the requested range has no holes, then splits/updates VMAs as needed to set the sealed flag over exactly `[start, end)`.
- Risks: hole detection is intentionally strict; partial ranges force VMA splitting, so failure can still arise from merge/split/max-VMA constraints. The actual enforcement of sealing is not in this file; callers must look elsewhere for operations that reject sealed VMAs.
- Study notes: pair this file with checks in other mm syscalls like `mprotect`/`mremap`/`munmap` paths where `vma_is_sealed()` or equivalent gating appears.

## `sources/bpf-next/mm/msync.c`
- Purpose: `msync()` syscall implementation over mapped file-backed ranges.
- Important symbols/config: single syscall body `SYSCALL_DEFINE3(msync)`; flag handling for `MS_ASYNC`, `MS_INVALIDATE`, `MS_SYNC`.
- Key dependencies: `find_vma()`, `mmap_read_lock`, `vfs_fsync_range()`, VMA/file offset calculation via `vm_pgoff`.
- Integration role: walks VMAs spanning the requested range, ignores holes but returns `-ENOMEM` afterward, and for `MS_SYNC` on shared file mappings temporarily drops `mmap_lock` to fsync the file range.
- Risks: the lock drop/reacquire around `vfs_fsync_range()` means the VMA set can change between iterations; the code compensates by restarting lookup at `start`. `MS_INVALIDATE` rejects locked VMAs with `-EBUSY`.
- Study notes: behavior is intentionally conservative and much simpler than older `msync` expectations; `MS_ASYNC` is effectively a no-op aside from validation/hole handling.
