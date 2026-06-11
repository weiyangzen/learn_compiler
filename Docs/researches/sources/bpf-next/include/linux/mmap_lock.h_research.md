# Research: sources/bpf-next/include/linux/mmap_lock.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmap_lock.h`
- Purpose: wrapper API around `mm_struct.mmap_lock` plus per-VMA locking protocol, tracing, assertions, and guard helpers.
- Important symbols/config:
  - Tracepoints and trace helpers: `mmap_lock_start_locking`, `mmap_lock_acquire_returned`, `mmap_lock_released`.
  - Basic assertions: `mmap_assert_locked()`, `mmap_assert_write_locked()`.
  - Under `CONFIG_PER_VMA_LOCK`, defines VMA lockdep integration, `mm_lock_seqcount_*()`, speculative sequence helpers, VMA read/write lock helpers, attach/detach protocol, and RCU-based lookup APIs (`lock_vma_under_rcu`, `lock_next_vma`).
  - High-level mmap lock helpers: `mmap_write_lock*`, `mmap_write_unlock`, `mmap_write_downgrade`, `mmap_read_lock*`, `mmap_read_unlock`, `mmap_lock_is_contended`.
  - `DEFINE_GUARD(mmap_read_lock, ...)` enables cleanup-scope guard usage.
- Dependencies/integration:
  - Directly depends on `mm_types.h`, `mmdebug.h`, rwsems, lockdep, rcuwait, and scheduler/mm helpers.
  - Core VMA mutation code, fault paths, RCU VMA lookup, and notifier registration use this layer instead of raw rwsem operations.
- Risks:
  - Per-VMA locking semantics are nonstandard: write acquisition is per-VMA but release is effectively via `mm_lock_seq` on mmap unlock/downgrade.
  - `vm_refcnt` state encoding is subtle; incorrect transitions can misclassify attached/detached/read-excluded states.
  - Lockdep coverage is intentionally approximate for VMA write locks.
- Study notes:
  - The comments around `vm_refcnt`, `__vma_are_readers_excluded()`, and `vma_end_write_all()` are the key to understanding the model.
  - Compare CONFIG_PER_VMA_LOCK and fallback stubs; many callers rely on the abstraction, not the implementation.
