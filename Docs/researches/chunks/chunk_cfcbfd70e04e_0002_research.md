# Chunk Research: chunk_cfcbfd70e04e_0002

Source path: `sources/linux/fs/nfs/nfs4proc.c`
Line range: 9528-10750

## Scope

This chunk is the final slice of `nfs4proc.c`. It begins immediately after the body of a prior helper, then finishes NFSv4.1 reclaim-complete wiring, pNFS layout RPC procedures, NFSv4.1 SECINFO_NO_NAME/root-security probing, TEST_STATEID/FREE_STATEID support, minor-version operation tables, inode operation tables, server cloning, the exported NFSv4 RPC operation vector, and NFSv4 xattr handler registration.

Most code in this range is glue between the generic NFS client, the NFSv4.1/v4.2 protocol operation table, the Linux RPC task engine, pNFS layout infrastructure, state recovery, security flavor selection, VFS inode/xattr callbacks, and module-visible NFSv4 client operations.

## APIs And Data Defined

- `nfs41_proc_reclaim_complete(struct nfs_client *clp, const struct cred *cred)` issues a synchronous NFSv4.1 `RECLAIM_COMPLETE` operation with `one_fs = 0` through `clp->cl_rpcclient`, using `nfs4_reclaim_complete_call_ops`.
- `nfs4_layoutget_prepare`, `nfs4_layoutget_done`, `nfs4_layoutget_handle_exception`, `nfs4_layoutget_release`, `nfs4_layoutget_call_ops`, and `nfs4_proc_layoutget` implement the client-side pNFS `LAYOUTGET` RPC lifecycle. `nfs4_proc_layoutget` returns either a `struct pnfs_layout_segment *` or an `ERR_PTR(status)`.
- `max_response_pages(struct nfs_server *server)` exposes a small helper that converts the session `max_resp_sz` into an NFS page-array length.
- `nfs4_layoutreturn_prepare`, `nfs4_layoutreturn_done`, `nfs4_layoutreturn_release`, `nfs4_layoutreturn_call_ops`, and `nfs4_proc_layoutreturn` implement synchronous or asynchronous pNFS `LAYOUTRETURN`, including retry decisions and final layout-segment freeing/requeue behavior.
- `_nfs4_proc_getdeviceinfo` and exported `nfs4_proc_getdeviceinfo` fetch pNFS device information, set `pdev->nocache` if the server did not promise the requested device notifications, trace the operation, and retry through `nfs4_handle_exception`.
- `nfs4_layoutcommit_prepare`, `nfs4_layoutcommit_done`, `nfs4_layoutcommit_release`, `nfs4_layoutcommit_ops`, and `nfs4_proc_layoutcommit` implement pNFS `LAYOUTCOMMIT` in sync or async mode.
- `_nfs41_proc_secinfo_no_name`, `nfs41_proc_secinfo_no_name`, and `nfs41_find_root_sec` probe allowed root security flavors, preferring integrity-protected machine credentials when available and falling back to current RPC client/user credentials or the older guess-and-check root lookup.
- `_nfs41_test_stateid`, `nfs4_handle_delay_or_session_error`, and `nfs41_test_stateid` implement `TEST_STATEID` with retries for delay and session errors.
- `struct nfs_free_stateid_data`, `nfs41_free_stateid_prepare`, `nfs41_free_stateid_done`, `nfs41_free_stateid_release`, `nfs41_free_stateid_ops`, `nfs41_free_stateid`, and `nfs41_free_lock_state` implement asynchronous `FREE_STATEID` and hook it into lock-state cleanup.
- `nfs41_match_stateid` and exported `nfs4_match_stateid` provide NFSv4.1-specific and generic stateid comparison helpers.
- `nfs41_sequence_slot_ops`, `nfs41_reboot_recovery_ops`, `nfs41_nograce_recovery_ops`, `nfs41_state_renewal_ops`, and `nfs41_mig_recovery_ops` are operation vectors for sequence-slot handling, state recovery, lease renewal, and migration support.
- `nfs_alloc_no_seqid` is a minor-version op stub that always returns `NULL`.
- `nfs_v4_1_minor_ops`, optional `nfs_v4_2_minor_ops`, and `nfs_v4_minor_ops[]` define per-minor-version capabilities and callback dispatch tables.
- `nfs4_listxattr`, `nfs4_enable_swap`, `nfs4_disable_swap`, `nfs4_dir_inode_operations`, and `nfs4_file_inode_operations` provide VFS inode-operation integration.
- `nfs4_clone_server` wraps `nfs_clone_server`, applies NFSv4 session read/write and xattr size limits, and allocates the delegation hash for cloned servers.
- `nfs_v4_clientops` is the major exported `struct nfs_rpc_ops` table for NFSv4. It connects the generic NFS client to NFSv4 procedures for mount/root lookup, namespace operations, I/O, commit, locking, delegation, client/server lifecycle, trunking, and swap handling.
- `nfs4_xattr_nfs4_acl_handler`, `nfs4_xattr_nfs4_dacl_handler`, `nfs4_xattr_nfs4_sacl_handler`, optional `nfs4_xattr_nfs4_user_handler`, and `nfs4_xattr_handlers[]` register supported NFSv4 xattr namespaces.

## Control Flow

The reclaim-complete path allocates `nfs4_reclaim_complete_data`, initializes sequence arguments with a privileged slot request, fills an RPC message, and runs it synchronously through `nfs4_call_sync_custom`. The callback table used by the task is defined here, but the prepare/done/free callback bodies are split with the previous chunk.

`nfs4_proc_layoutget` initializes sequence state, runs an asynchronous movable RPC task, waits for completion, and then decides between error translation, retry, or successful layout processing. Its exception handler first frees the sequence slot, normalizes `exception->state` and `exception->stateid`, maps layout-specific server errors to Linux errors, and invokes generic NFSv4 exception handling when the error is not fully resolved locally. Invalid layout stateids are handled under `inode->i_lock`, with dirty data committed and invalid layout segments freed before retry.

`nfs4_proc_layoutreturn` protects the call with `nfs4_state_protect`, optionally grabs an active inode for asynchronous operation, initializes a sequence, runs the RPC task, and returns immediately for async mode. Its done callback treats selected transport failures as nonfatal, retries recoverable network/session/delay cases, refreshes old stateids when possible, suppresses layout-return stateid processing when needed, and restarts the RPC after freeing the current sequence slot. Release either frees returned layout segments or asks pNFS to retry later, then drops layout, inode, credential, private-driver, and calldata references.

`nfs4_proc_getdeviceinfo` is a retry wrapper around `_nfs4_proc_getdeviceinfo`. The inner call prepares `GETDEVICEINFO`, requests change/delete notifications, uses `nfs4_call_sync`, updates cacheability based on returned notification support, and traces the result.

`nfs4_proc_layoutcommit` follows the same RPC-task pattern. For async calls it grabs an active inode and marks the task async; for sync calls it returns `task->tk_status`. Its done callback ignores layout-recall/no-layout style protocol failures, retries generic recoverable errors, and the release callback performs pNFS cleanup plus forced weak-cache-consistency inode update.

The SECINFO path first tries integrity-protected `SECINFO_NO_NAME` using client machine credentials when the client can provide integrity. If that path is unavailable or reports `WRONGSEC`, it retries using the mounted filesystem RPC client and current credentials. `nfs41_find_root_sec` allocates one page for the flavor list, asks for SECINFO_NO_NAME, optionally falls back to `nfs4_find_root_sec`, then iterates returned flavors and calls `nfs4_lookup_root_sec` for the first flavor allowed by `server->auth_info`.

`nfs41_test_stateid` calls `_nfs41_test_stateid` in a retry loop. `_nfs41_test_stateid` may switch to a state-protected RPC client, sends `TEST_STATEID`, returns transport/compound errors directly, and otherwise converts the protocol result field to the caller's negative status convention. The retry helper only handles NFS4ERR_DELAY/RETRY_UNCACHED_REP and session-management errors.

`nfs41_free_stateid` is always asynchronous. It takes a client reference, applies state protection, allocates calldata, copies the stateid, initializes a privileged or nonprivileged sequence, starts the task, drops the task reference, marks the caller's stateid as freed, and lets the release callback drop the client reference. `nfs41_free_lock_state` calls this before local lock-state cleanup.

The end of the chunk is mostly static dispatch data. Minor-version tables select v4.1/v4.2 capabilities and callbacks; VFS operation tables map inode methods to NFS helpers; `nfs_v4_clientops` maps the generic NFS layer to NFSv4 procedure implementations; xattr handler arrays expose NFSv4 ACL/DACL/SACL, security-label, and v4.2 user-xattr support depending on configuration.

## State And Data Effects

- RPC sequence state is initialized and freed through `nfs4_init_sequence`, `nfs4_setup_sequence`, `nfs41_sequence_process`, `nfs41_sequence_done`, and `nfs4_sequence_free_slot`. Bad restart paths must free slots before `rpc_restart_call_prepare`.
- pNFS layout state is mutated through `pnfs_layout_process`, `pnfs_mark_layout_stateid_invalid`, `pnfs_free_lseg_list`, `pnfs_layoutreturn_free_lsegs`, `pnfs_layoutreturn_retry_later`, `pnfs_cleanup_layoutcommit`, and `pnfs_layoutget_free`.
- `nfs4_layoutget_handle_exception` may set `exception->retry`, `exception->timeout`, `exception->state`, and `exception->stateid`, which feeds caller-side recovery and retry decisions.
- Layout return and layout commit async modes keep inodes active with `nfs_igrab_and_active` and release them through `nfs_iput_and_deactive`; credentials are retained by callers and dropped in release callbacks with `put_cred`.
- `pdev->nocache` is set by device-info probing when returned notification support is incomplete.
- SECINFO/root security probing reads and filters `server->auth_info`, fills a temporary `struct nfs4_secinfo_flavors` page, and maps `-EACCES` to `-EPERM` for root security lookup.
- `nfs41_free_stateid` changes the caller-visible `stateid->type` to `NFS4_FREED_STATEID_TYPE` after launching the async RPC.
- `nfs41_match_stateid` treats matching `other` fields plus equal sequence ids as matching, and also treats either zero sequence id as a wildcard-style match for v4.1 stateids.
- Swap enable/disable modifies `clp->cl_state` bits and wakes waiters so the NFSv4 state manager stays running or exits appropriately for swap use.
- `nfs4_clone_server` creates a cloned server and then applies session size limits and delegation-hash allocation before returning it.

## Dependencies

- RPC task infrastructure: `struct rpc_message`, `struct rpc_task_setup`, `rpc_run_task`, `rpc_wait_for_completion_task`, `rpc_put_task`, `rpc_exit`, `rpc_restart_call_prepare`, task status fields, and flags such as `RPC_TASK_ASYNC`, `RPC_TASK_MOVEABLE`, `RPC_TASK_CRED_NOREF`, `RPC_TASK_NO_ROUND_ROBIN`, and `RPC_TASK_NETUNREACH_FATAL`.
- NFSv4 procedure table entries in `nfs4_procedures[]`: `NFSPROC4_CLNT_RECLAIM_COMPLETE`, `LAYOUTGET`, `LAYOUTRETURN`, `GETDEVICEINFO`, `LAYOUTCOMMIT`, `SECINFO_NO_NAME`, `TEST_STATEID`, and `FREE_STATEID`.
- NFSv4 sequence/session helpers: `nfs4_init_sequence`, `nfs4_setup_sequence`, `nfs41_sequence_process`, `nfs41_sequence_done`, `nfs4_sequence_free_slot`, `nfs4_call_sync`, `nfs4_call_sync_custom`, `nfs4_call_sync_sequence`, `nfs4_state_protect`, and session recovery helpers.
- pNFS subsystem functions and data types: `struct nfs4_layoutget`, `struct nfs4_layoutreturn`, `struct nfs4_layoutcommit_data`, `struct pnfs_layout_hdr`, `struct pnfs_layout_segment`, `struct pnfs_device`, `pnfs_layout_is_valid`, `pnfs_layout_process`, `pnfs_layoutget_free`, `pnfs_layoutreturn_free_lsegs`, `pnfs_layoutreturn_retry_later`, and layout stateid helpers.
- State recovery and exception helpers: `nfs4_handle_exception`, `nfs4_do_handle_exception`, `nfs4_async_handle_error`, `nfs4_update_delay`, `nfs4_schedule_session_recovery`, `nfs4_test_session_trunk`, and many recovery callbacks defined outside this chunk.
- VFS and NFS core operations: `nfs_create`, `nfs_lookup`, `nfs_atomic_open`, `nfs_link`, `nfs_unlink`, `nfs_permission`, `nfs_getattr`, `nfs_setattr`, file operation table `nfs4_file_operations`, dentry operations `nfs4_dentry_operations`, and generic client/server helpers used by `nfs_v4_clientops`.
- Security and xattr dependencies: `_nfs4_is_integrity_protected`, `nfs4_get_clid_cred`, `rpcauth_get_pseudoflavor`, `nfs_auth_info_match`, `security_inode_listsecurity`, `generic_listxattr`, NFSv4 ACL/DACL/SACL xattr callbacks, optional security-label and v4.2 user-xattr callbacks.
- Compile-time configuration affects exported tables through `CONFIG_NFS_V4_0`, `CONFIG_NFS_V4_2`, and `CONFIG_NFS_V4_SECURITY_LABEL`.

## Risks And Invariants

- Sequence slots must be freed exactly once on completed/restarted paths. Layout-get and layout-return explicitly free slots in exception/restart/release code; missing or double frees would corrupt session slot accounting.
- Async RPC launch paths must preserve all referenced objects until release. The layout-return, layout-commit, and free-stateid paths rely on active inode grabs, client refcounts, credential references, layout header references, and private layout-driver cleanup callbacks.
- `nfs41_free_stateid` increments `clp->cl_count` before allocation, but the visible `data = kmalloc_obj(*data); if (!data) return -ENOMEM;` path does not drop the client reference in this chunk. This is a risk point that should be checked against surrounding code/history.
- `nfs41_free_stateid` also returns `PTR_ERR(task)` when `rpc_run_task` fails after allocating calldata and taking a client reference; this chunk does not visibly free `data` or drop `clp` on that path. Whether `rpc_run_task` consumes callback data on failure is an important external contract.
- `nfs4_proc_layoutreturn` returns `PTR_ERR(task)` on `rpc_run_task` failure after possibly taking `lrp->inode`; this chunk does not visibly invoke the release path there. That makes the RPC-task setup failure contract and caller ownership rules important.
- pNFS error mappings are semantic API. For example `LAYOUTUNAVAILABLE` becomes `-ENODATA` to force in-band I/O, `BADLAYOUT`/zero-minlength `LAYOUTTRYLATER` become `-EOVERFLOW`, and recall/return conflicts become `-ERECALLCONFLICT`.
- `nfs4_layoutget_handle_exception` relies on `inode->i_lock` when inspecting and invalidating layout stateid fields. Locking rules must match pNFS layout-header ownership outside this chunk.
- SECINFO_NO_NAME intentionally falls back from integrity-protected machine credentials to current filesystem credentials for deployed servers that incorrectly return `WRONGSEC`. Tightening that behavior risks mount/root lookup regressions.
- `nfs41_match_stateid` allows sequence id zero on either side to match. Generic callers must understand this v4.1 stateid wildcard behavior.
- `nfs4_listxattr` carefully maintains the remaining buffer size while appending generic, security, and NFSv4 user xattr names. Size accounting changes can create `-ERANGE` regressions or xattr list truncation.
- The operation tables at the end are high-blast-radius dispatch points. Any wrong function pointer changes normal file operations, state recovery, minor-version capability negotiation, xattr exposure, or mount/server lifecycle behavior.

## Unresolved Cross-Chunk References

- Line 9528 is only a closing brace from a prior function. The definitions of `nfs4_reclaim_complete_prepare`, `nfs4_reclaim_complete_done`, and `nfs4_free_reclaim_complete_data` are outside this chunk but are required to understand `nfs4_reclaim_complete_call_ops`.
- Many function pointers installed in `nfs_v4_1_minor_ops`, `nfs_v4_2_minor_ops`, and `nfs_v4_clientops` are defined earlier in `nfs4proc.c` or in other NFS files, including client initialization, open/lock reclaim, expired-state recovery, migration, filesystem operations, I/O setup/done callbacks, delegation handling, and trunking.
- The struct definitions for all RPC argument/result/calldata objects are outside this chunk, so field lifetimes and ownership rules must be verified against headers and earlier chunks.
- The NFSv4 procedure table `nfs4_procedures[]` and its XDR encoders/decoders are outside this range; this chunk assumes the argument/result structures match those procedure slots.
- pNFS layout-driver callbacks and private data semantics are external, especially `lrp->ld_private.ops->free`, layoutcommit cleanup, and layout segment processing.
- Optional xattr handlers referenced behind `CONFIG_NFS_V4_SECURITY_LABEL` and `CONFIG_NFS_V4_2` include callbacks defined outside this chunk.
- This is the file tail. No later in-file chunk remains to resolve references; unresolved symbols must be resolved from earlier chunks, headers, or other compilation units.
