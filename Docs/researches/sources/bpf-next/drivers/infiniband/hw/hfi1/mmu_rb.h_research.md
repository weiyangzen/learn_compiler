# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/mmu_rb.h

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/mmu_rb.h`
- Purpose: public interface for the MMU notifier + interval-tree cache described in `mmu_rb.c`.
- Important symbols:
  - `struct mmu_rb_node`: tracked interval with `addr`, `len`, cached `__last`, rb-tree node, list entry, handler pointer, and kref.
  - `struct mmu_rb_ops`: callback contract for `filter`, `remove`, and `evict`.
  - `struct mmu_rb_handler`: owns the MMU notifier, tree root, lock, LRU/delete lists, work item, workqueue, and callback context.
  - Exported APIs: register/unregister/insert/release/evict/get_first.
- Dependencies: `hfi.h` for core kernel types/macros and the surrounding driver environment.
- Integration role: boundary between generic interval/MM invalidation logic and subsystem-specific object removal policies.
- Risks: API comments encode critical locking/sleeping rules; misuse would cause deadlocks or invalid sleeps in notifier context.
- Study notes: `root` is explicitly cacheline-aligned; the handler layout is tuned for lock contention and lookup performance.
