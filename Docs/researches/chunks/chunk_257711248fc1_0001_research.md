# Chunk Research: chunk_257711248fc1_0001

Source path: `sources/linux/fs/nfs/nfs4proc.c`
Line range: 1-9527

## Scope

This chunk is the opening and dominant body of the Linux NFSv4 client procedure implementation. It covers common NFSv4 error and retry handling, NFSv4.1 sequence-slot management, synchronous/asynchronous RPC call scaffolding, open/close stateid lifecycle, delegation return and recovery, most VFS-facing file and directory operations, read/write/commit setup and completion, ACL and security-label xattrs, byte-range locking, referral and migration discovery, SECINFO, client ID negotiation, session creation/destruction, periodic SEQUENCE renewal, and the beginning of RECLAIM_COMPLETE support.

The requested range ends before the file's later pNFS layout operations, FREE_STATEID implementation, minor-version operation tables, inode operation tables, client ops table, and final xattr handler arrays.

## APIs And Entry Points

- Exported or externally visible state/error helpers include `nfs4_handle_exception`, `nfs4_async_handle_error`, `nfs41_sequence_done`, `nfs4_sequence_done`, `nfs4_setup_sequence`, `nfs4_call_sync_sequence`, `nfs4_call_sync`, `renew_lease`, `do_renew_lease`, `nfs4_update_changeattr`, `update_open_stateid`, `nfs_state_clear_open_state_flags`, `nfs_state_clear_delegation`, `nfs_finish_clear_delegation_stateid`, `nfs4_set_rw_stateid`, `nfs4_bitmask_set`, and `nfs4_buf_to_pages_noslab`.
- Open and recovery entry points include `nfs4_open_reclaim`, `nfs4_open_expired`, `nfs41_open_expired`, `nfs4_open_delegation_recall`, `nfs4_atomic_open`, and the core open path rooted at `nfs4_do_open`.
- Close and delegation APIs include `nfs4_do_close`, `nfs4_close_context`, and `nfs4_proc_delegreturn`.
- VFS procedure implementations visible here include getattr, setattr, lookup, lookup parent, access, readlink, create, remove, rmdir, async unlink setup/done, async rename setup/done, link, symlink, mkdir, readdir, mknod, statfs, fsinfo, and pathconf.
- I/O procedure hooks include read setup/done, pgio RPC prepare, write setup/done, cache-consistency bitmask selection, async commit setup/done, and synchronous `nfs4_proc_commit`.
- ACL and xattr entry points include NFSv4 ACL get/set helpers for ACL/DACL/SACL, security label get/set under `CONFIG_NFS_V4_SECURITY_LABEL`, and NFSv4.2 user xattr get/set/list helpers under `CONFIG_NFS_V4_2`.
- Locking entry points include `nfs4_proc_getlk`, `nfs4_proc_unlck`, `nfs4_proc_setlk`, lock reclaim/expired helpers, lease add/delete/set, and `nfs4_lock_delegation_recall`.
- Mount, referral, migration, and security discovery entry points include `nfs4_server_capabilities`, `nfs4_proc_get_rootfh`, `nfs4_find_root_sec`, `nfs4_proc_lookup_mountpoint`, `nfs4_proc_fs_locations`, `nfs4_proc_get_locations`, `nfs4_proc_fsid_present`, and `nfs4_proc_secinfo`.
- Client/session setup APIs include NFSv4.0 `nfs4_proc_setclientid` and `nfs4_proc_setclientid_confirm`, NFSv4.1+ `nfs4_proc_exchange_id`, `nfs4_proc_bind_conn_to_session`, `nfs4_test_session_trunk`, `nfs4_destroy_clientid`, `nfs4_proc_get_lease_time`, `nfs4_proc_create_session`, `nfs4_proc_destroy_session`, async/sync SEQUENCE renewal, and the start of RECLAIM_COMPLETE support.

## Data And Constants

- Attribute request bitmaps define the default GETATTR surface and special subsets for pNFS open, open without attributes, statfs, pathconf, fsinfo, and fs_locations.
- `NFS4_VALID_ATTRS` lists VFS attributes accepted by NFSv4 setattr logic.
- `NFS4_POLL_RETRY_MIN` and `NFS4_POLL_RETRY_MAX` bound exponential retry delay for `NFS4ERR_DELAY`, grace, recall conflict, and similar transient statuses.
- Security-label helpers select either `server->attr_bitmask` or `server->attr_bitmask_nl` depending on whether a label should be requested.
- `struct nfs4_opendata`, `struct nfs4_closedata`, `struct nfs4_delegreturndata`, `struct nfs4_unlockdata`, `struct nfs4_lockdata`, `struct nfs4_createdata`, and several small RPC callback-private structs carry request arguments, results, sequence data, cached fattrs, stateids, timestamps, retransmit counts, credentials, and pNFS layoutreturn-on-close data through asynchronous RPC callbacks.
- Server capability probing populates `server->attr_bitmask`, `attr_bitmask_nl`, `cache_consistency_bitmask`, `exclcreat_bitmask`, `acl_bitmask`, `fh_expire_type`, `fattr_valid`, pNFS layout support, and capability flags such as ACLs, symlinks, hardlinks, security labels, fs_locations, open-XOR delegation, delegated timestamp support, directory delegation, READ_PLUS, and xattrs.
- State protection negotiation uses `nfs4_sp4_mach_cred_request` and `clp->cl_sp4_flags` to decide whether cleanup, pNFS cleanup, SECINFO, stateid, write, and commit operations may use machine credentials.

## Control Flow

Most synchronous procedures follow a repeated pattern: prepare args/results, call `nfs4_init_sequence`, invoke `nfs4_call_sync` or `nfs4_do_call_sync`, trace the result, pass errors through `nfs4_handle_exception`, and retry while `exception.retry` is set. On success, callers refresh fattrs, update inode cache validity, update directory change attributes, renew leases, or instantiate dentries.

Asynchronous operations use `rpc_call_ops` triplets. The prepare callback waits on seqids if needed, allocates/attaches an NFSv4.1 session slot with `nfs4_setup_sequence`, and may suppress the RPC by clearing `task->tk_action` when cached or delegated state makes the wire operation unnecessary. The done callback first runs `nfs4_sequence_done` or `nfs41_sequence_done`, then handles operation-specific status, retry, lease renewal, and stateid updates. The release callback frees seqids, state references, dentries, fattrs, pNFS layoutreturn data, labels, and private allocation.

`nfs4_do_handle_exception` is the central error dispatch. It maps stateid expiry/revocation to inode or state recovery, lease/clientid/session errors to state-manager recovery, MOVED and LEASE_MOVED to migration recovery, transient delay/grace/layout conflicts to exponential delay, retry-only statuses to immediate retry, and unsupported NFSv4 server statuses to ordinary Linux errno values via `nfs4_map_errors`.

NFSv4.1 session sequencing is driven by slot allocation and `SEQUENCE` status processing. Success acks the slot sequence number, renews the lease, handles sequence flags, and updates target slot IDs. BADSESSION, DEADSESSION, connection-not-bound, bad slot, bad high slot, and sequence misorder cases either schedule session recovery, probe a sequence on the same slot, restart with a new sequence number, or delay and retry.

The open path starts with state-owner lookup and expired lease recovery, chooses a claim type (`CLAIM_NULL`, `CLAIM_FH`, `CLAIM_PREVIOUS`, or delegation claims), optionally uses cached state or a valid delegation, otherwise sends OPEN and possible OPEN_CONFIRM, converts returned data to an `nfs4_state`, processes delegations, verifies access bits, attaches open context, handles exclusive-create attribute follow-up with SETATTR, and updates pNFS layout-open results.

Close/Open downgrade control flow computes whether the last close for each mode requires `CLOSE` or only `OPEN_DOWNGRADE`. It synchronizes open stateids, optionally waits for layoutreturn, requests close-to-open cache consistency attributes when no read delegation exists, handles `OLD_STATEID` by refreshing from open state, and clears local open-state flags only after matching the argument stateid.

Read, write, and commit setup is designed for page-IO callers. Prepare selects a current read/write stateid from open/delegation/lock state, detects bad contexts, attaches sequence data, and for writes optionally requests cache-consistency attributes unless pNFS or direct I/O make them inappropriate. Completion handles stateid-expired races by comparing with the current stateid and restarting if the request used stale state.

Locking has a local-first shape. SETLK probes local lock state, caches locks when a delegation is present, otherwise sends LOCK with either open-to-lock-owner setup or an existing lock stateid. UNLOCK applies the local unlock before the RPC, then sends LOCKU when the lock owner has initialized server state. Blocking locks either poll with exponential timeout or wait on `cl_lock_waitq` when the server advertised MAY_NOTIFY_LOCK.

Referral and migration paths treat `NFS4ERR_MOVED` specially. Lookup can fetch fs_locations and synthesize referral attributes if the returned fsid differs; otherwise MOVED falls back into migration recovery. NFSv4.1 migration recovery uses GET_LOCATIONS and FSID_PRESENT compounds with privileged sequence operations to clear lease-moved server state.

Client/session setup flows through SETCLIENTID/CONFIRM for v4.0 and EXCHANGE_ID/CREATE_SESSION for v4.1+. EXCHANGE_ID builds a stable client owner string, validates exchange flags, negotiates state protection, records server owner/scope/implementation IDs, and preserves the verifier used later for trunking tests. CREATE_SESSION validates negotiated fore/back channel sizes, updates session state, initializes slot tables, and probes trunked transports.

## State And Side Effects

- Lease state is renewed via `cl_last_renewal` after successful OPEN, CLOSE, SETATTR with context, READ/WRITE, DELEGRETURN, SETCLIENTID, EXCHANGE_ID, and successful sequence-bearing compounds.
- Inode cache validity is actively managed. Directory-changing operations update change attributes and invalidate lookup/data/nlink metadata. Link/unlink/rename/create/mkdir/mknod/symlink paths update parent change counters and nlink hints. SETATTR and ACL updates invalidate affected attribute, ACL, access, xattr, size, mode, owner, time, and block caches.
- Open state is held in `struct nfs4_state`: mode reference counters (`n_rdonly`, `n_wronly`, `n_rdwr`), open/delegation stateid fields, seqlock-protected updates, open mode flags, reclaim flags, and waiters for ordered stateid progression.
- Delegation state controls cached opens, delegated attributes, local lock caching, close-to-open attribute requests, lease eligibility, and layout return decisions. Incompatible delegations are returned before opening with insufficient rights or before metadata/ACL-changing operations.
- Lock state is tracked per `struct nfs4_lock_state`, including lock stateids, seqids, initialization/lost/unlocking flags, and interactions with VFS file locks.
- Session state includes slot-table allocation, draining flags, target/highest slot IDs, sequence number history, per-slot privilege marking, backchannel attributes, and recovery scheduling.
- Credential state is significant. User credentials are used for ordinary file operations; machine credentials can protect cleanup, stateid, SECINFO, write, and commit operations when SP4_MACH_CRED negotiation permits; delegation credentials are used for delegated stateids when available.
- ACL and xattr state is cached in `NFS_I(inode)->nfs4_acl` and NFSv4.2 xattr cache helpers; ACL set operations invalidate access and ACL caches.
- pNFS state is affected through layoutget-on-open parsing, layoutreturn-on-close/delegreturn, layout invalidation on stale handles, and layout driver setup from FSINFO.

## Dependencies

- RPC and SUNRPC infrastructure: `rpc_run_task`, `rpc_call_sync`, `rpc_wait_for_completion_task`, `rpc_restart_call_prepare`, `rpc_delay`, `rpc_sleep_on`, transport release, xprt iteration, auth creation, RPC credentials, and `rpc_call_ops`.
- NFSv4 XDR procedure table entries in `nfs4_procedures[]` for OPEN, OPEN_CONFIRM, CLOSE, OPEN_DOWNGRADE, SETATTR, GETATTR, LOOKUP, ACCESS, READLINK, CREATE, REMOVE, RENAME, LINK, READDIR, READ/READ_PLUS, WRITE, COMMIT, GETACL/SETACL, SETCLIENTID, DELEGRETURN, LOCK/LOCKT/LOCKU, FS_LOCATIONS, SECINFO, BIND_CONN_TO_SESSION, EXCHANGE_ID, DESTROY_CLIENTID, GET_LEASE_TIME, CREATE_SESSION, DESTROY_SESSION, SEQUENCE, and RECLAIM_COMPLETE.
- NFS client state-manager APIs from nearby files: lease/session/stateid recovery scheduling, client recovery waits, migration recovery, state owner and open-state allocation, seqid allocation/release/confirmation, lock-state setup, delegation lookup/set/return/reclaim, inode revalidation and cache invalidation, and pNFS helpers.
- VFS and kernel primitives: dentries, inodes, folios/pages, file locks, leases, xattrs, idmapped xattr signatures, inode i_version, spinlocks, seqlocks, RCU, wait queues, refcounts, krefs, `jiffies`, freezer-aware sleep states, and credentials.
- Security and labeling dependencies: LSM `security_dentry_init_security`, `security_release_secctx`, `security_ismaclabel`, and NFS security label encoding/decoding.
- Conditional feature dependencies: `CONFIG_NFS_V4_SECURITY_LABEL`, `CONFIG_NFS_V4_2`, `CONFIG_NFS_V4_2_READ_PLUS`, and `CONFIG_NFS_V4_1_MIGRATION` materially alter available APIs and requested attributes.
- Header-local dependencies include `nfs4_fs.h`, `delegation.h`, `internal.h`, `callback.h`, `pnfs.h`, `nfs4idmap.h`, `nfs4session.h`, `nfs40.h`, `nfs42.h`, and `nfs4trace.h`.

## Risks And Invariants

- Stateid ordering is a core invariant. Open stateid updates intentionally wait for sequential progression under sessions; mishandling `OLD_STATEID`, out-of-order OPEN/CLOSE, or delegation replacement can leak state, use stale authority, or corrupt local open mode accounting.
- Sequence slots must always be released exactly once. Many paths call `nfs4_sequence_done`, `nfs4_sequence_process`, or `nfs4_sequence_free_slot`; cancellation, cached-open suppression, retries, and session recovery all carry double-free or leak risk.
- Retry loops must not spin without backoff. Transient NFS4ERR_DELAY/GRACE and soft-error mounts are bounded through timeout/retrans counters; bypassing these helpers can produce unbounded waits or user-visible wrong errno.
- Error mapping must prevent raw protocol errors from leaking to user space unless upper layers expect them. `nfs4_map_errors` centralizes this, but many state-manager paths intentionally handle negative NFS4ERR values before mapping.
- Open, close, lock, and unlock seqids are serialized with `nfs_wait_on_sequence`, `nfs_release_seqid`, and `nfs_confirm_seqid`. Releasing too early or failing to confirm after successful state-owner creation can desynchronize client and server.
- Delegation return paths must coordinate with pNFS layout return and delegated timestamps. Returning a delegation without flushing/returning layout or setting delegated atime/mtime can lose cache consistency data.
- Directory changeattr updates depend on server atomic change_info. If `cinfo.atomic` or before/after versions do not match expectations, this code deliberately invalidates broader caches.
- The code frequently strips attributes from bitmaps when delegations make client-side values authoritative. Incorrect bitmask trimming can either miss required revalidation or request unsupported/incorrect attributes.
- Security-sensitive paths choose between user creds, machine creds, and delegation creds. Wrong credential selection can violate server state protection, fail SECINFO, or return misleading access errors.
- ACL GET caching uses a length-only cache when data exceeds a page-sized optimistic request. Consumers must distinguish "length known" from "data cached"; otherwise getxattr can return stale or incomplete data.
- NFSv4.2 xattr helpers rely on cached NFS_ACCESS_XA* permissions as an optimization only. Server-side permission decisions can still differ, so RPC errors must remain authoritative.
- The chunk contains many async cancellation cleanup paths. Release callbacks may close a state that was opened by a cancelled request, unlock a cancelled lock, or skip cleanup on incomplete RPCs; these paths are fragile because they run after task status and local state may already have changed.

## Unresolved Cross-Chunk References

- `nfs4_reclaim_complete_call_ops` and the public procedure that uses `nfs4_reclaim_complete_prepare/done/free` begin after line 9527, so RECLAIM_COMPLETE control flow is only partially visible.
- pNFS layout operations after this chunk include LAYOUTGET, LAYOUTRETURN, GETDEVICEINFO, LAYOUTCOMMIT, stateid free helpers, and related error handling referenced by open/close/delegreturn code here.
- Minor-version operation tables and `nfs_v4_clientops` are outside this chunk; they determine which visible functions are installed for v4.0, v4.1, and v4.2 clients.
- Final inode operations and xattr handler arrays are outside this range; the visible VFS and xattr helper functions are not wired to the VFS in this chunk.
- `nfs41_test_stateid` and `nfs41_free_stateid` are forward-declared and used for expired stateid handling here, but their definitions are later in the file.
- Many core helpers are defined in other NFS files: state manager recovery, delegation management, pNFS layout logic, XDR encode/decode, lock context handling, NFSv4.2 xattr RPCs, idmapping, mount/session setup, and tracepoint definitions.
- The exact semantics of each `nfs4_procedures[]` entry and each argument/result struct are outside this chunk in NFSv4 XDR and internal headers.
