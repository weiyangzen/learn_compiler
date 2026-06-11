# Research: sources/bpf-next/drivers/infiniband/core/rdma_core.c

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/rdma_core.c`
Purpose: core uverbs object lifecycle manager for userspace RDMA objects, covering allocation, lookup, locking, destruction, fd-backed objects, IDR/XArray-backed handles, and ufile teardown.

- Important symbols: `uverbs_uobject_put()`, `uverbs_try_lock_object()`, `uobj_destroy()`, `rdma_lookup_get_uobject()`, `rdma_alloc_begin_uobject()`, `rdma_alloc_commit_uobject()`, `rdma_alloc_abort_uobject()`, `rdma_lookup_put_uobject()`, `uverbs_destroy_ufile_hw()`, and exported type classes `uverbs_idr_class` / `uverbs_fd_class`.
- Locking model: `uobj->usecnt` is a custom lock state machine: positive for shared readers, `-1` for exclusive writer, unchanged for destroy lookups. `hw_destroy_rwsem` serializes hardware teardown versus normal operations. Object memory lifetime is `kref`-based with `kfree_rcu`.
- Handle backends: IDR/XArray objects reserve a slot with `NULL`, then commit by storing the `uobj`; fd objects allocate an anonymous inode fd and later install it. Backend-specific hooks live in `struct uverbs_obj_type_class`.
- Dependencies: `ib_uverbs_file`, `ib_uobject`, `uverbs_attr_bundle`, XArray, anon inodes, rdmacg charging, restrack/ucontext cleanup, and device disassociation SRCU.
- Integration role: this is the dispatcher/glue between uAPI method handlers and driver object implementations. Drivers plug in `alloc_begin`, `destroy_hw`, `remove_handle`, `lookup_get`, and related hooks; command paths call `uverbs_get_uobject_from_file()` and `uverbs_finalize_object()`.
- Risks: lifetime rules are subtle, especially around DESTROY mode, RCU visibility in the XArray, and fd release paths; partial destroy failures intentionally leak until later cleanup; several comments describe invariants that callers must uphold.
- Study notes: pair this with `rdma_core.h` for API surface and with `uverbs_types.h`/driver object classes for actual per-object semantics.
