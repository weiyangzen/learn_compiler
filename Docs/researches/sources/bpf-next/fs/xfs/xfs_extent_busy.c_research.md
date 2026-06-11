# Research: sources/bpf-next/fs/xfs/xfs_extent_busy.c

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_extent_busy.c`
- Implements the per-group “busy extent” tracker used to prevent immediate reuse of recently freed extents until log/discard state is safe; storage is an rbtree plus list plus generation/waitqueue in `struct xfs_extent_busy_tree`.
- Main operations are insert/search/reuse/trim/clear/flush/wait. `xfs_extent_busy_update_extent` is the critical allocator interaction: it may shrink/remove busy records, force the log, or defer on discard-in-progress. Dependencies include transaction busy lists, `xfs_log_force`, AG/rtgroup iteration, and discard state flags.
- Risks center on concurrency and correctness under memory reuse pressure: tree/list immutability constraints prevent splitting entries, forcing retries and log pushes; `busy_gen`/waitqueue semantics are subtle and callers must recheck state after wakeup. Study note: the code treats “busy” as both allocation exclusion and deferred discard bookkeeping.
