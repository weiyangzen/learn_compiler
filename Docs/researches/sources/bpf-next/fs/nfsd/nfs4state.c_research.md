# Research: sources/bpf-next/fs/nfsd/nfs4state.c

Source group: `group-003619-4373f4814a84`
Grouped report: `Docs/researches/groups/group-003619-4373f4814a84_research.md`

## `sources/bpf-next/fs/nfsd/nfs4state.c`

Purpose: core NFSv4 server state-management implementation for knfsd. It owns client/session lifecycle, stateid allocation and validation, open/lock/delegation state, replay/duplicate reply cache, grace-period handling, revocation, and background cleanup.

Important symbols and configuration:
- Special stateids and helpers: `one_stateid`, `zero_stateid`, `currentstateid`, `close_stateid`, plus `ZERO_STATEID`, `ONE_STATEID`, `CURRENT_STATEID`, `CLOSE_STATEID`.
- Global state/control: `current_sessionid`, `nfsd_delegts_enabled`, `num_delegations`, `max_delegations`, `laundry_wq`, `nfs4_file_rhltable`, `nfsd_slot_shrinker`.
- Memory caches: `client_slab`, `openowner_slab`, `lockowner_slab`, `file_slab`, `stateid_slab`, `deleg_slab`, `odstate_slab`.
- Locking primitives and queues: `close_wq`, `expiry_wq`, `blocked_delegations_lock`, per-net `client_lock`, `deleg_lock`, `blocked_locks_lock`, `s2s_cp_lock`.
- State containers: `nfs4_client`, `nfsd4_session`, `nfs4_stid`, `nfs4_ol_stateid`, `nfs4_delegation`, `nfs4_openowner`, `nfs4_lockowner`, `nfs4_file`, `nfs4_clnt_odstate`, `nfs4_cpntf_state`.
- Callback ops tables: `nfsd4_cb_recall_ops`, `nfsd4_cb_notify_lock_ops`, `nfsd4_cb_getattr_ops`, `nfsd4_cb_recall_any_ops`.
- Compile-time feature branches are visible for `CONFIG_NFSD_PNFS`, `CONFIG_NFSD_SCSILAYOUT`, `CONFIG_NFSD_V4_2_INTER_SSC`, and debug behavior under `CONFIG_SUNRPC_DEBUG`.

Dependencies visible in this file:
- VFS/file-locking/lease infrastructure: `kernel_setlease`, `vfs_lock_file`, `vfs_test_lock`, `notify_change`, `locks_*`, `filp_close`, inode/file helpers.
- SUNRPC/NFS server plumbing: RPC creds, transports, callbacks, XDR buffers/streams, `svc_rqst`, `nfsd_file_*`, `fh_verify`, `nfsd_permission`, `nfsd_setattr`, tracing.
- Generic kernel infra: `idr`, `rhashtable/rhltable`, `shrinker`, workqueues, RCU, `seq_file`, RB trees, atomics/refcounts, `fsnotify`.
- Integration with other NFSD subsystems is explicit through calls such as `nfsd4_return_all_file_layouts`, `nfsd4_close_layout`, `nfsd4_async_copy_reaper`, `nfsd4_client_tracking_*`, `nfsd4_probe_callback*`, `nfsd4_shutdown_copy`, `nfsd4_return_all_client_layouts`.

Integration role:
- Handles NFSv4 protocol ops including `EXCHANGE_ID`, `CREATE_SESSION`, `SEQUENCE`, `DESTROY_SESSION`, `DESTROY_CLIENTID`, `SETCLIENTID`, `SETCLIENTID_CONFIRM`, `OPEN`, `OPEN_CONFIRM`, `OPEN_DOWNGRADE`, `CLOSE`, `RENEW`, `LOCK`, `LOCKT`, `LOCKU`, `DELEGRETURN`, `TEST_STATEID`, `FREE_STATEID`, `RECLAIM_COMPLETE`.
- Bridges protocol state to kernel resources: maps NFS stateids to `struct file`, POSIX locks, leases, and inode/filehandle identity.
- Maintains per-net-namespace state lifecycle: startup/shutdown, grace periods, reclaim tracking, periodic laundromat cleanup, shrinker-triggered courtesy-client/delegation reaping.
- Exposes debug/admin surface via nfsd pseudo-fs client files: `info`, `states`, `ctl`.

Key implementation themes:
- Session/replay correctness: `check_slot_seqid`, `nfsd4_store_cache_entry`, `nfsd4_replay_cache_entry`, session slot growth/shrinking, per-openowner replay tracking for v4.0.
- Share reservation accounting: access/deny bitmaps on `nfs4_ol_stateid`, per-file access counters and `fi_share_deny`, plus downgrade/recalculation helpers.
- Delegation management: issuance (`nfs4_set_delegation`), recall callbacks, write-deleg GETATTR conflict resolution via `CB_GETATTR`, bloom-filter-based temporary blocking of reissued delegations after recall.
- Cleanup/revocation: explicit unhash/free phases for open/lock/deleg states, admin revoke path `nfsd4_revoke_states`, client expiration, courtesy-client handling, revoked-state retention differences between NFSv4.0 and 4.1+.

Risks and tricky areas:
- Heavy concurrency and lock ordering complexity: frequent interplay among `client_lock`, `cl_lock`, `fi_lock`, `deleg_lock`, `sc_lock`, and `st_mutex`; many helpers rely on exact lock context.
- Lifetime management is subtle: stateids, owners, sessions, blocked locks, delegations, and files use mixed `refcount`, `atomic`, `kref`, RCU, and unhashed-but-live states.
- Protocol edge cases are numerous: special stateids, replay semantics, admin-revoked vs revoked vs closed status, v4.0 vs sessioned v4.1+ behavior, grace-period exceptions, MACH_CRED enforcement.
- Delegation correctness depends on VFS lease behavior and callback progress; fallback paths recall or revoke on timeout/failure.
- Share-mode enforcement is intentionally incomplete per in-file comment: bitmaps track historical access/deny usage only partially.

Study notes:
- Read the file as four strata: client/session management, stateid/open-lock lifecycle, delegation/callback handling, and background cleanup/shrinkers.
- The most important invariants are around “hashed vs unhashed” objects and who still owns the last reference after unhash.
- `nfsd4_process_open1`/`nfsd4_process_open2` and `nfs4_preprocess_stateid_op` are good entry points for understanding open/stateid flow.
- `nfs4_laundromat` is the operational cleanup hub; it ties together grace completion, expired clients, recalled delegations, blocked locks, and async copy cleanup.
- `seq_file` emitters (`client_info_show`, `states_show`) provide a compact summary of the model the code maintains.
