## `sources/bpf-next/fs/ocfs2/dlm/dlmconvert.c`
- Purpose: lock conversion path for OCFS2 DLM, handling both local-master conversions and remote-master RPC conversion requests/replies.
- Important symbols:
  - `dlmconvert_master()` is the public local-master entrypoint. It serializes on `res->spinlock`, sets `DLM_LOCK_RES_IN_PROGRESS`, reserves an AST slot, calls `__dlmconvert_master()`, then handles AST queueing and thread kicking.
  - `__dlmconvert_master()` is the core state machine. It rejects double-convert and non-granted-lock converts, handles LVB semantics (`DLM_LKSB_GET_LVB` / `DLM_LKSB_PUT_LVB`), grants in place for downconverts or compatible upconverts, otherwise moves the lock from `granted` to `converting`.
  - `dlmconvert_remote()` stages local state for a remote conversion, sends `DLM_CONVERT_LOCK_MSG`, and reverts with `dlm_revert_pending_convert()` on failure.
  - `dlm_send_remote_convert_request()` builds `struct dlm_convert_lock`, optionally appends the LVB via `kvec`, and maps transport failures to DLM status, especially `DLM_RECOVERING` on node death.
  - `dlm_convert_lock_handler()` is the master-side network handler that looks up the target `lockres`/lock, applies GET/PUT LVB flags, invokes `__dlmconvert_master()`, and returns a `dlm_status`.
- Dependencies/configuration: depends on DLM queue/list discipline (`granted`, `converting`), AST reservation/release helpers, `o2net_send_message_vec()`, recovery state bits, and network message types defined elsewhere.
- Integration role: this is the convert half of the lock lifecycle, complementing creation/unlock/mastering code. It bridges caller-visible lock mode changes with cluster RPC and local wait/AST machinery.
- Risks:
  - Locking is subtle: comments explicitly note `__dlmconvert_master()` is the only function here requiring `res->spinlock` on entry and returning with it held.
  - Conversion correctness depends on list membership and `convert_type` invariants; any queue corruption becomes denial or recovery churn.
  - Remote failure handling is intentionally optimistic and retries through higher layers; incorrect `convert_pending` handling could strand locks.
- Study notes: track how `LKM_VALBLK`, `LKM_GET_LVB`, and `LKM_PUT_LVB` alter both flags sent over the wire and final LVB copying into `res->lvb`.

## `sources/bpf-next/fs/ocfs2/dlm/dlmconvert.h`
- Purpose: exports the two public conversion entrypoints.
- Important symbols:
  - `dlmconvert_master(...)`
  - `dlmconvert_remote(...)`
- Dependencies/configuration: only forward-declares use of `struct dlm_ctxt`, `struct dlm_lock_resource`, `struct dlm_lock`, and `enum dlm_status` via included headers at call sites.
- Integration role: lets `dlmlock.c` dispatch convert requests based on whether the local node is current master.
- Risks: minimal; interface stability matters because the convert path threads AST and recovery side effects through these calls.
- Study notes: header is intentionally narrow; nearly all convert behavior is private to `dlmconvert.c`.

## `sources/bpf-next/fs/ocfs2/dlm/dlmdebug.c`
- Purpose: debug/inspection support for DLM state, both printk-style helpers and `debugfs` views under `CONFIG_DEBUG_FS`.
- Important symbols:
  - `dlm_print_one_lock_resource()` / `__dlm_print_one_lock_resource()` dump lockres ownership, state, refmap, queues, AST reservations, and per-lock details.
  - `dlm_errname()` maps `enum dlm_status` to printable names.
  - `stringify_lockname()` contains OCFS2-specific decoding of some lock names, notably dentry lock formatting.
  - `dump_mle()` and `dlm_print_one_mle()` expose master list entry state, node maps, refs, and event/use flags.
  - `debug_*_open/read/release` plus seq/debugfs plumbing expose `dlm_state`, `locking_state`, `mle_state`, and `purge_list`.
- Dependencies/configuration:
  - Uses `debugfs`, `seq_file`, page allocations, bitmap helpers, and OCFS2 cluster constants like `O2NM_MAX_NODES`.
  - `CONFIG_DEBUG_FS` gates most runtime file interfaces; the printk helpers and `dlm_errname()` remain available regardless.
- Integration role: operational introspection layer for diagnosing queueing, ownership, recovery, purge, and migration problems in live kernels.
- Risks:
  - Debug output takes spinlocks and walks internal queues; safe for diagnostics, but noisy or expensive in pathological states.
  - `dlm_print_one_mle()` allocates and formats but does not emit the buffer directly in the visible code; it appears intended for side effects through `dump_mle()` population, so its utility should be checked in broader context.
  - Debugfs snapshots are one-page buffers and may truncate large state dumps.
- Study notes: `locking_state` format is structured (`NAME:`, `LRES:`, `LOCK:` lines), which is useful if any tooling parses it.

## `sources/bpf-next/fs/ocfs2/dlm/dlmdebug.h`
- Purpose: declarations for debug helpers and `debugfs` lifecycle hooks, with no-op stubs when `CONFIG_DEBUG_FS` is disabled.
- Important symbols:
  - `struct debug_lockres` holds seq/debugfs iteration state for lock resource dumping.
  - Exported helpers: `dlm_print_one_mle()`, `dlm_debug_init()`, `dlm_create_debugfs_subroot()`, `dlm_destroy_debugfs_subroot()`, `dlm_create_debugfs_root()`, `dlm_destroy_debugfs_root()`.
- Dependencies/configuration: `CONFIG_DEBUG_FS` controls whether real functions or inline stubs are compiled.
- Integration role: allows core DLM code to call debug setup/teardown unconditionally without scattering ifdefs.
- Risks: low; the main concern is callers assuming debugfs side effects exist when the build uses stubbed versions.
- Study notes: this header is the compile-time boundary between core DLM logic and optional observability plumbing.

## `sources/bpf-next/fs/ocfs2/dlm/dlmdomain.c`
- Purpose: lifecycle management for DLM domains: allocate/join/register, protocol negotiation, network handler registration, leave/shutdown, and cluster membership validation.
- Important symbols:
  - Global domain registry: `dlm_domain_lock`, `dlm_domains`, `dlm_domain_events`.
  - Protocol/versioning: static `dlm_protocol = {1,3}`, `dlm_protocol_compare()`, `dlm_query_join_proto_check()`, join wire-packet encode/decode helpers.
  - Lockres/domain lookup and storage: `__dlm_insert_lockres()`, `__dlm_unhash_lockres()`, `__dlm_lookup_lockres[_full]()`, `dlm_lookup_lockres()`, `__dlm_lookup_domain[_full]()`.
  - Join path: `dlm_register_domain()`, `dlm_alloc_ctxt()`, `dlm_join_domain()`, `dlm_try_to_join_domain()`, `dlm_request_join()`, `dlm_send_join_asserts()`, region/nodeinfo validation helpers.
  - Leave path: `dlm_unregister_domain()`, `dlm_begin_exit_domain()`, `dlm_migrate_all_locks()`, `dlm_mark_domain_leaving()`, `dlm_leave_domain()`, `dlm_complete_dlm_shutdown()`.
  - Handler registration: `dlm_register_domain_handlers()` for per-domain DLM traffic, `dlm_register_net_handlers()` for global join/query traffic, plus `module_init`/`module_exit`.
  - Eviction callbacks: `dlm_setup_eviction_cb()`, `dlm_register_eviction_cb()`, `dlm_unregister_eviction_cb()`, `dlm_fire_domain_eviction_callbacks()`.
- Dependencies/configuration:
  - Strongly coupled to `o2hb` heartbeat, `o2net` transport, node manager APIs, recovery threads, worker queues, and debugfs hooks.
  - Build-time module entrypoints initialize slab caches and global handlers.
- Integration role: this is the top-level coordinator for cluster membership and per-domain runtime. Other DLM files assume a joined `dlm_ctxt`, valid protocol negotiation, registered message handlers, and initialized worker/recovery threads.
- Risks:
  - Join/leave is retry-heavy and distributed; races with node death, recovery, and concurrent joins are handled via backoff and state bits, but the code path is complex.
  - Lock ordering is explicitly documented and critical.
  - Compatibility checks are asymmetric by design: major mismatch or requester-minor older than existing is rejected; negotiated minors are reduced to the smallest compatible version.
  - Shutdown depends on migrating all lock resources out before fully leaving; failures can stall on repeated `-EAGAIN`.
- Study notes:
  - The join handshake has three validation layers visible here: live-node agreement, protocol agreement, and optional heartbeat-region/nodeinfo agreement for protocol >= 1.1.
  - `DLM_CTXT_NEW`, `JOINED`, `IN_SHUTDOWN`, and `LEAVING` are the key domain-state transitions surfaced in this file.

## `sources/bpf-next/fs/ocfs2/dlm/dlmdomain.h`
- Purpose: small public domain-state helpers and exports for the global domain registry.
- Important symbols:
  - `extern spinlock_t dlm_domain_lock;`
  - `extern struct list_head dlm_domains;`
  - Inline predicates `dlm_joined()` and `dlm_shutting_down()`.
  - `dlm_fire_domain_eviction_callbacks()`.
- Dependencies/configuration: depends on `struct dlm_ctxt` state values being defined in shared DLM headers.
- Integration role: lightweight API used by other DLM components to query domain state without open-coding lock acquisition.
- Risks: the helpers only test one state each; callers needing broader “usable domain” semantics must use the appropriate function elsewhere, not these inlines.
- Study notes: `dlm_domain_fully_joined()` in `dlmdomain.c` is intentionally broader than `dlm_joined()`.

## `sources/bpf-next/fs/ocfs2/dlm/dlmlock.c`
- Purpose: lock creation/acquisition path, including local-master grant logic, remote request submission, lock object lifetime, and the top-level `dlmlock()` API that also routes convert requests.
- Important symbols:
  - Slab/cache and cookie state: `dlm_lock_cache`, `dlm_cookie_lock`, `dlm_next_cookie`, `dlm_init_lock_cache()`, `dlm_destroy_lock_cache()`, `dlm_get_next_cookie()`.
  - Lock lifetime: `dlm_init_lock()`, `dlm_new_lock()`, `dlm_lock_get()`, `dlm_lock_put()`, `dlm_lock_release()`, `dlm_lock_attach_lockres()`, `dlm_lock_detach_lockres()`.
  - Granting logic: `dlm_can_grant_new_lock()` checks compatibility against `granted` and `converting`; `dlmlock_master()` grants immediately or queues on `blocked`.
  - Remote acquisition: `dlmlock_remote()` stages local blocked-queue state and sends `DLM_CREATE_LOCK_MSG` via `dlm_send_remote_lock_request()`.
  - Network entrypoint: `dlm_create_lock_handler()` reconstructs a remote lock on the master, resolves the target lockres, and runs `dlmlock_master()`.
  - Public API: `dlmlock()` validates args, distinguishes new lock vs `LKM_CONVERT`, acquires/creates the lockres, waits for recovery as needed, dispatches to local/remote create or convert paths, and handles retry on `DLM_RECOVERING` / `DLM_MIGRATING` / `DLM_FORWARD`.
- Dependencies/configuration:
  - Depends on `dlmconvert_*` for conversions, `dlm_get_lock_resource()` for mastering/lookup, transport RPC, recovery waits, AST queueing, and `DLM_LKSB_GET_LVB` flag conventions.
- Integration role: primary caller-facing lock operation entrypoint for OCFS2 DLM. It ties lock object allocation to lockres mastering, transport, recovery, and AST delivery.
- Risks:
  - `dlmlock()` is intentionally complex and mixes create/convert/recovery special cases, especially for the `$RECOVERY` lock.
  - Remote paths mutate local queues before transport; failure unwind must exactly mirror queued state.
  - Cookie generation embeds node number in the top byte and wraps after exhausting the lower 56 bits.
  - Correctness depends on queue membership, inflight lockres refs, and eventual AST/BAST processing elsewhere.
- Study notes:
  - `LKM_VALBLK` on create becomes `LKM_GET_LVB` only for PR/EX-class requests here.
  - For converts, the API enforces stable callback/lksb identity across the original lock and the convert request.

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
