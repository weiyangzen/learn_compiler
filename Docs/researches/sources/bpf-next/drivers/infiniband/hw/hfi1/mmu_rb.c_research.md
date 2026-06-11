# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/mmu_rb.c

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/mmu_rb.c`
- Purpose: interval-tree/MMU-notifier helper for tracking user virtual address ranges and asynchronously removing cached objects when mappings are invalidated or evicted.
- Important symbols:
  - `INTERVAL_TREE_DEFINE(...)` builds the interval-tree primitives over `struct mmu_rb_node`.
  - `hfi1_mmu_rb_register()/unregister()` allocate the handler, register/unregister the MMU notifier, and manage workqueue-backed deferred deletion.
  - `hfi1_mmu_rb_insert()` inserts non-overlapping intervals and links them into an LRU list.
  - `hfi1_mmu_rb_get_first()` and `__mmu_rb_search()` search by address range, optionally using a caller-provided `filter`.
  - `hfi1_mmu_rb_release()`, `release_nolock()`, `release_immediate()`, and `handle_remove()` implement two-stage deletion so removal callbacks may sleep outside MMU notifier context.
  - `mmu_notifier_range_start()` removes overlapping nodes on invalidation and queues them for deferred cleanup.
- Dependencies: Linux MMU notifier API, interval tree macros, workqueues, krefs, list/rbtree primitives, and HFI1 tracepoints.
- Integration role: generic infrastructure for HFI1 features that pin or cache VA ranges and need invalidation on unmap/mprotect-like events.
- Risks:
  - Current task must match `handler->mn.mm`; register/insert/evict rely on `current->mm` checks and will fail silently or with `-EPERM` otherwise.
  - Removal callback rules are strict: `filter`/`evict` must not sleep; only `remove` may sleep.
  - Lifetime correctness depends on callers honoring kref semantics and not invoking release paths while holding `handler->lock`.
- Study notes: the design separates fast lookup/invalidations under a spinlock from slow cleanup on a workqueue. The LRU list is also the eviction order.
