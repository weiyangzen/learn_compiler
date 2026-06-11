# Research: sources/bpf-next/fs/ocfs2/dlm/dlmthread.c

Source group: `group-003642-44d72cbff43a`
Grouped report: `Docs/researches/groups/group-003642-44d72cbff43a_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmthread.c`
- Purpose: background DLM maintenance thread for two jobs: purge unused lock resources and process dirty mastered resources by reshuffling grant/convert/block queues and delivering AST/BAST callbacks.
- Important symbols: `__dlm_wait_on_lockres_flags()` sleeps on resource state bits while temporarily dropping `res->spinlock`. `__dlm_lockres_unused()` defines the exact purge eligibility predicate: no locks, no inflight locks, not dirty, not recovering, empty `refmap`. `__dlm_lockres_calc_usage()` moves resources onto/off `dlm->purge_list`. `dlm_thread()` is the main loop, bounded by `DLM_THREAD_MAX_DIRTY` per pass.
- Queue processing: `dlm_shuffle_lists()` is the central grant algorithm. It scans `converting` first, then `blocked`, checks compatibility against `granted`/`converting`, updates `highest_blocked`, queues BASTs for blockers, and when grantable moves the target to `granted` and queues ASTs. It requires the resource not be migrating/recovering/in-progress.
- AST/BAST delivery: `dlm_flush_asts()` drains `pending_asts` and `pending_basts` under `dlm->ast_lock`, hands local callbacks to `dlm_do_local_ast()` / `dlm_do_local_bast()` and remote notifications to `dlm_do_remote_ast()` / `dlm_send_proxy_bast()`, then clears pending flags and releases AST reservations.
- Purging: `dlm_run_purge_list()` walks `dlm->purge_list`, respects `DLM_PURGE_INTERVAL_MS` unless shutting down, skips resources that became used, are migrating, or still have `inflight_assert_workers`, and calls `dlm_purge_lockres()`. Secondary resources may send a deref to the master before unhashed destruction; `__dlm_do_purge_lockres()` is the lower-level unhasher used elsewhere.
- Dependencies/integration: depends on DLM resource ownership/state bits, tracking lists, AST reservation helpers, remote deref (`dlm_drop_lockres_ref()`), and recovery/migration flags set in other files. `dlm_kick_thread()` is the common integration hook from lock/unlock/recovery paths.
- Risks: correctness depends on disciplined lock ordering among `dlm->spinlock`, `res->spinlock`, and `dlm->ast_lock`. Re-dirtying a resource while it is off the list is expected, so refcount/list handling is delicate. Many invalid states are fatal with `BUG_ON()`, especially owner mismatches or purging a supposedly unused but still referenced resource.
- Study notes: the “dirty list” is only for locally mastered resources; secondary queues are never shuffled. Purge semantics are stronger than “no locks” because `refmap`, inflight creation, and recovery flags all keep a resource alive.
