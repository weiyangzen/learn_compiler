# Research: sources/bpf-next/fs/xfs/libxfs/xfs_defer.c

Source group: `group-003687-c6ab11d21f54`
Grouped report: `Docs/researches/groups/group-003687-c6ab11d21f54_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_defer.c`
- Purpose: generic deferred-operations engine for XFS transactions, handling intent/done log items, transaction rolling, paused work, recovery capture, and resource carry-forward across rolls.
- Important symbols: `struct xfs_defer_pending` cache, `xfs_defer_create_{intent,intents,done}`, `xfs_defer_finish_{one,noroll}`, `xfs_defer_trans_roll`, `xfs_defer_relog`, `xfs_defer_{add,cancel,move}`, capture/recovery helpers, and the barrier defer type `xfs_barrier_defer_type`.
- Dependencies: depends on transaction/log infrastructure, inode/buffer log items, and per-operation callback tables from `xfs_defer.h`. It also initializes caches for rmap/refcount/bmap/extfree/attr/exchmaps deferred item types.
- Integration role: central scheduler for metadata work that cannot complete in one transaction because of locking order or reservation limits. Other subsystems enqueue work here and provide callbacks for logging, finishing, relogging, cancellation, and recovery replay.
- Risks: correctness depends on exact intent/done ordering across transaction rolls, especially the `-EAGAIN` continuation protocol in `xfs_defer_finish_one`. Held-resource preservation is bounded by fixed array sizes, and exceeding them is treated as corruption. The barrier type intentionally cannot finish work; it only separates adjacent deferred batches. Visible code also has a small trace-side oddity in `xfs_defer_add_barrier`, where the newly allocated `dfp` is not assigned before tracing.
- Study notes: the big block comment is the design document. Follow that with `xfs_defer_finish_noroll`, then `xfs_defer_finish_one`, then the capture/continue path for log recovery. This file is orchestration, not the actual metadata mutation logic.
