# Research: sources/bpf-next/fs/gfs2/glock.c

Source group: `group-003588-c33c1f08bc69`
Grouped report: `Docs/researches/groups/group-003588-c33c1f08bc69_research.md`

## `sources/bpf-next/fs/gfs2/glock.c`
- Purpose: core clustered lock manager shim for in-memory “glocks”. It implements glock lookup/creation, holder queuing, grant compatibility, promotion/demotion, async completion handling, LRU disposal, debugfs inspection, and delete/eviction side work.
- Important symbols: `gfs2_glock_get/put`, `gfs2_glock_nq/dq`, `gfs2_glock_async_wait`, `run_queue`, `do_xmote`, `finish_xmote`, `request_demote`, `gfs2_glock_complete`, `gfs2_glock_cb`, `find_insert_glock`, `gfs2_gl_hash_clear`, and the debugfs seq/show helpers.
- Configuration and data structures: uses a global `rhashtable` (`gl_hash_table`) keyed by `struct lm_lockname`; waiters sit in `gl->gl_holders`; shrinker-backed global LRU uses `lru_list`/`lru_count`; workqueues drive delayed processing through `gl_work` and `gl_delete`.
- Dependencies: relies on `incore.h` state bits/struct layouts, `glops` callbacks (`go_sync`, `go_inval`, `go_instantiate`, `go_callback`, `go_xmote_bh`), lock manager ops from `sd_lockstruct.ls_ops`, inode lookup helpers for delete verification, and debugfs/seq_file infrastructure for observability.
- Integration role: this is the central arbitration layer for all higher-level GFS2 operations. File, inode, rgrp, quota, journal, and iopen users all acquire glocks through this machinery, so subsystem correctness depends on its compatibility rules (`may_grant`) and state transitions.
- Risks: very concurrency-sensitive. It mixes `lockref`, RCU, wait bits, workqueue ref passing, cancellation, and async DLM callbacks. Bugs here can produce stuck holders, premature frees, deadlocks, or stale state after recovery/withdrawal. Recursive-lock detection in `add_to_queue()` currently hard-`BUG()`s.
- Study notes: focus first on holder lifecycle (`__gfs2_holder_init` -> `gfs2_glock_nq` -> wait/promote -> `gfs2_glock_dq` -> `gfs2_holder_uninit`). Then study how demotion and DLM replies are serialized through `GLF_LOCK`, `GLF_DEMOTE*`, `GLF_HAVE_REPLY`, and queued work rather than being completed inline.
