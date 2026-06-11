# Research: sources/bpf-next/fs/ocfs2/dlm/dlmmaster.c

Source group: `group-003641-b2288311bf4f`
Grouped report: `Docs/researches/groups/group-003641-b2288311bf4f_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmmaster.c`
- Purpose: lock resource mastery, master list entry (MLE) tracking, assert-master propagation, lockres migration, reference-map maintenance, and cleanup on node death.
- Important symbols:
  - Transport/error helpers: `dlm_is_host_down()`.
  - MLE lifecycle: `dlm_init_mle_cache()`, `dlm_destroy_mle_cache()`, `dlm_init_mle()`, `dlm_find_mle()`, `__dlm_insert_mle()`, `__dlm_unlink_mle()`, `dlm_put_mle[_inuse]()`, heartbeat attachment helpers.
  - Lockres cache/lifetime: `dlm_init_master_caches()`, `dlm_destroy_master_caches()`, `dlm_new_lockres()`, `dlm_lockres_put()`, `dlm_init_lockres()`.
  - Lockres lookup/mastering entrypoint: `dlm_get_lock_resource()` allocates lockres/MLEs, serializes mastery, waits for recovery if needed, runs master requests, and finally clears `DLM_LOCK_RES_IN_PROGRESS`.
  - Master election: `dlm_do_master_request()`, `dlm_master_request_handler()`, `dlm_wait_for_lock_mastery()`, `dlm_restart_lock_mastery()`.
  - Ownership assertion: `dlm_do_assert_master()`, `dlm_assert_master_handler()`, `dlm_assert_master_post_handler()`, `dlm_dispatch_assert_master()`, `dlm_assert_master_worker()`.
  - Refmap maintenance: `dlm_drop_lockres_ref()`, `dlm_deref_lockres_handler()`, `dlm_deref_lockres_done_handler()`, `dlm_deref_lockres_worker()`.
  - Migration: `dlm_is_lockres_migratable()`, `dlm_pick_migration_target()`, `dlm_mark_lockres_migrating()`, `dlm_migrate_lockres()`, `dlm_migrate_request_handler()`, `dlm_finish_migration()`, `dlm_remove_nonlocal_locks()`, `dlm_empty_lockres()`.
  - AST reservation/migration barrier: `__dlm_lockres_reserve_ast()` and `dlm_lockres_release_ast()`.
  - Failure cleanup: `dlm_clean_master_list()`, `dlm_force_free_mles()`, `dlm_pre_master_reco_lockres()`.
- Dependencies/configuration:
  - Relies on domain maps, heartbeat-driven node up/down callbacks, workqueues, `o2net` messaging, per-lockres queues, and recovery/migration state bits defined in common DLM headers.
  - Uses multiple slab caches: lockres names, lock resources, and MLEs.
- Integration role: this is the distributed ownership core of the DLM. `dlmlock.c` and `dlmconvert.c` depend on lockres ownership chosen and maintained here; `dlmdomain.c` relies on its cleanup/migration during leave and recovery.
- Risks:
  - Extremely sensitive locking and reference-counting logic across `dlm->spinlock`, `master_lock`, `res->spinlock`, and `mle->spinlock`.
  - MLE state transitions (`BLOCK`, `MASTER`, `MIGRATION`) are central invariants; bad refcounts or stale list membership lead to `BUG()` paths.
  - Migration correctness depends on AST quiescing via `asts_reserved` plus `DLM_LOCK_RES_BLOCK_DIRTY` / `MIGRATING` coordination.
  - Cleanup on node death restarts or rewrites ownership state; this is intentionally restart-heavy and can loop during churn.
- Study notes:
  - The file’s conceptual split is useful: MLE tracking, master election, assert propagation, refmap/deref, then migration.
  - `maybe_map`, `vote_map`, `response_map`, and `node_map` together describe the election protocol state for each lock name.
