# Research: sources/bpf-next/fs/xfs/xfs_trans_ail.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_trans_ail.c`
- Purpose: implements XFS AIL management, i.e. the ordered in-memory list of committed log items that still pin log tail progress. It handles insertion/removal, cursor-safe traversal, tail-LSN updates, and the `xfsaild` push thread.
- Important symbols: `struct xfs_ail`, cursor helpers (`xfs_trans_ail_cursor_*`), splice/delete helpers (`xfs_ail_splice`, `xfs_ail_delete`), push path (`xfsaild_push_item`, `xfsaild_process_logitem`, `xfsaild_push`), daemon main loop `xfsaild`, bulk update API `xfs_trans_ail_update_bulk`, delete API `xfs_trans_ail_delete`.
- Dependencies/config: heavy use of list APIs, spinlocks, waitqueues, kthreads, XFS LSN comparison/macros, log item ops (`iop_push`), delayed-write buffer submission, tracepoints, stats, and shutdown/error-tag injection. `DEBUG` enables sorted-order validation via `xfs_ail_check`.
- Integration role: central bridge between transaction commit/relog activity and log-space reclamation. AIL min/max LSN feeds log tail accounting; `xfsaild` pushes dirty metadata/buffers so log space can be freed; bulk update path is the main transaction-side insertion/reposition mechanism.
- Risks: cursor invalidation uses tagged pointers (`low bit == invalid`), so misuse would be subtle; push callbacks may drop/reacquire `ail_lock`, making post-push dereferences unsafe; deletion/update correctness directly affects tail-LSN and log-space wakeups; daemon backoff thresholds (`100`, `1000`, `90%`) are heuristic and latency-sensitive.
- Study notes: follow `xfs_trans_ail_update_bulk` -> `xfs_ail_update_finish` for commit-side flow, and `xfsaild_push` -> `xfsaild_process_logitem` for reclaim flow. Tail-space accounting is concentrated in `__xfs_ail_assign_tail_lsn`.
