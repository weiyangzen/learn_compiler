# Research: sources/bpf-next/fs/nfs/nfs4proc.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/fs/nfs/nfs4proc.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/fs/nfs/nfs4proc.c/chunk-2241d4b673ba-00001-of-00002_research.md` |
| 2 | 262144-294924 | `Docs/researches/chunks/sources/bpf-next/fs/nfs/nfs4proc.c/chunk-2241d4b673ba-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2241d4b673ba-00001-of-00002`

## `sources/bpf-next/fs/nfs/nfs4proc.c`

**Purpose:** Client-side NFSv4 procedure implementation for Linux NFS. This chunk covers large parts of NFSv4 RPC orchestration: attribute bitmaps, lease renewal, sequence/session slot handling, open/close state management, delegation recall/return, lookup/create/remove/rename/link/read/write/commit, ACL/xattr/security-label operations, lock handling, client ID/session negotiation, migration/trunking, and recovery/error retry paths.

**Important symbols and configuration:**
- Compile-time paths include `CONFIG_NFS_V4_SECURITY_LABEL`, `CONFIG_NFS_V4_2`, and `CONFIG_NFS_V4_2_READ_PLUS`.
- Core constants/bitmaps: `NFS4_BITMASK_SZ`, `NFS4_POLL_RETRY_MIN/MAX`, `NFS4_VALID_ATTRS`, `nfs4_fattr_bitmap`, `nfs4_pnfs_open_bitmap`, `nfs4_statfs_bitmap`, `nfs4_fsinfo_bitmap`, `nfs4_fs_locations_bitmap`.
- Error/retry core: `nfs4_map_errors()`, `nfs4_do_handle_exception()`, `nfs4_handle_exception()`, `nfs4_async_handle_exception()`, `nfs4_async_handle_error()`.
- Session sequencing: `nfs4_init_sequence()`, `nfs4_setup_sequence()`, `nfs41_sequence_process()`, `nfs41_sequence_done()`, `_nfs41_proc_sequence()`.
- Open/state path: `nfs4_opendata_alloc/free`, `_nfs4_proc_open()`, `nfs4_do_open()`, `update_open_stateid()`, `nfs4_open_reclaim()`, `nfs4_open_expired()`.
- Close/delegation path: `nfs4_do_close()`, `nfs4_close_prepare/done`, `nfs4_proc_delegreturn()`, delegation stateid recovery helpers.
- File operation RPCs: lookup/getattr/setattr/access/readlink/create/remove/rmdir/unlink/rename/link/symlink/mkdir/readdir/mknod/statfs/fsinfo/pathconf.
- I/O setup: `nfs4_proc_read_setup()`, `nfs4_read_done()`, `nfs4_proc_write_setup()`, `nfs4_write_done()`, `nfs4_proc_commit_setup()`, `nfs4_proc_commit()`.
- ACL/xattr: `nfs4_proc_get_acl()`, `nfs4_proc_set_acl()`, NFSv4 ACL xattr handlers, optional security-label xattr handlers, optional NFSv4.2 user xattr handlers.
- Locking: `nfs4_proc_lock()`, `nfs4_proc_getlk()`, `nfs4_proc_setlk()`, `nfs4_proc_unlck()`, reclaim/expired/delegation-recall lock paths.
- Client/session setup: `nfs4_proc_setclientid()`, `nfs4_proc_setclientid_confirm()`, `nfs4_proc_exchange_id()`, `nfs4_proc_create_session()`, `nfs4_proc_destroy_session()`, `nfs4_destroy_clientid()`.

**Dependencies:** Heavy integration with Linux kernel VFS, inode/dentry locking, SUNRPC task APIs, NFS client internal state, pNFS, idmapping, LSM security labels, xattrs, folios/pages, file locking, tracepoints, and NFSv4.0/4.1/4.2 protocol definitions. It depends on local headers such as `nfs4_fs.h`, `delegation.h`, `internal.h`, `pnfs.h`, `nfs40.h`, `nfs42.h`, and `nfs4trace.h`.

**Integration role:** This file is a central bridge between VFS/NFS client operations and NFSv4 compound RPC procedures. It prepares RPC arguments, attaches sequence slots for NFSv4.1 sessions, interprets protocol errors, updates inode caches and NFS stateids, negotiates server capabilities, manages lease/session/client lifecycle, and coordinates pNFS layout returns with close/delegation paths.

**Risks and sharp edges:**
- Stateid sequencing is concurrency-sensitive; many paths rely on seqlocks, spinlocks, wait queues, seqids, and careful retry ordering.
- Error handling is protocol-specific; incorrect mapping or retry behavior can leak NFSv4 errors, cause infinite retry, or lose recovery.
- Delegation/open/lock recovery has many race windows, especially around revoked/expired stateids and cached opens.
- Session slot handling must avoid leaking slots or incrementing sequence numbers for unsent/restarted RPCs.
- ACL/xattr code allocates pages and copies user buffers; size limits and cleanup paths matter.
- Security-label paths depend on LSM context allocation/release and server capability bitmasks.
- The chunk ends mid-function at `nfs4_free_reclaim_complete_data`, so later reclaim-complete cleanup and subsequent operations are not visible.

**Study notes:** Read this file around “operation families”: exception handling first, then sequence/session handling, then open/close/delegation, then ordinary VFS ops, then I/O, ACL/xattr, locks, and client/session setup. Most public `nfs4_proc_*` functions wrap a lower `_nfs4_*` RPC helper in a retry loop using `nfs4_handle_exception()`. For ABI/protocol work, pay close attention to bitmask construction, stateid selection, sequence slot lifecycle, and minor-version conditionals.

### Chunk 2: `chunk-2241d4b673ba-00002-of-00002`

## `sources/bpf-next/fs/nfs/nfs4proc.c`

This chunk covers late NFSv4.1/v4.2 client procedure plumbing: pNFS layout RPCs, device-info retrieval, layout commit/return, SECINFO_NO_NAME root security discovery, TEST_STATEID/FREE_STATEID handling, minor-version operation tables, inode/xattr operation registration, and the exported NFSv4 client ops table.

Important symbols and configuration:

- `nfs41_proc_reclaim_complete()` issues global `RECLAIM_COMPLETE` using `nfs4_call_sync_custom()` and `nfs4_reclaim_complete_call_ops`.
- `nfs4_proc_layoutget()`, `nfs4_layoutget_handle_exception()`, and `nfs4_layoutget_call_ops` implement synchronous pNFS `LAYOUTGET`, including translation of layout-specific NFS errors to Linux errno values such as `-ENODATA`, `-EOVERFLOW`, `-ERECALLCONFLICT`, and `-EAGAIN`.
- `nfs4_proc_layoutreturn()` and `nfs4_layoutreturn_call_ops` implement `LAYOUTRETURN`, supporting async operation via `PNFS_FL_LAYOUTRETURN_ASYNC`, privileged sequence setup, state-protected credentials, retry-on-session-error behavior, and final layout segment cleanup or retry scheduling.
- `nfs4_proc_getdeviceinfo()` exports pNFS `GETDEVICEINFO` with exception retry handling; `_nfs4_proc_getdeviceinfo()` marks devices `nocache` if notifications are unsupported or incomplete.
- `nfs4_proc_layoutcommit()` sends `LAYOUTCOMMIT`, optionally async, and intentionally ignores several layout-related failures because they are not fatal for local cleanup.
- `_nfs41_proc_secinfo_no_name()`, `nfs41_proc_secinfo_no_name()`, and `nfs41_find_root_sec()` discover acceptable root security flavors, preferring integrity-protected machine credentials when available and falling back to the older root-security probing path on `WRONGSEC`/`ENOTSUPP`.
- `_nfs41_test_stateid()`, `nfs41_test_stateid()`, `nfs41_free_stateid()`, and `nfs41_free_lock_state()` implement NFSv4.1 stateid validation and asynchronous stateid release.
- `nfs41_match_stateid()` differs from simple equality by accepting matching `other` bytes with either equal `seqid` or one `seqid` equal to zero.
- `nfs_v4_1_minor_ops` and, under `CONFIG_NFS_V4_2`, `nfs_v4_2_minor_ops` register minor-version capabilities and operation callbacks.
- `nfs_v4_minor_ops[]` selects the minor-version ops tables based on build configuration.
- `nfs4_dir_inode_operations`, `nfs4_file_inode_operations`, `nfs_v4_clientops`, and `nfs4_xattr_handlers[]` wire NFSv4 behavior into VFS inode, xattr, and NFS client operation tables.

Dependencies and integration role:

- Heavily depends on Linux RPC task machinery: `rpc_run_task()`, `rpc_wait_for_completion_task()`, `rpc_put_task()`, `rpc_restart_call_prepare()`, `rpc_call_ops`, `rpc_message`, and `rpc_task_setup`.
- Integrates with NFSv4 session sequencing through `nfs4_init_sequence()`, `nfs4_setup_sequence()`, `nfs41_sequence_process()`, `nfs41_sequence_done()`, and `nfs4_sequence_free_slot()`.
- pNFS integration is central: uses `pnfs_layout_process()`, `pnfs_layoutget_free()`, `pnfs_mark_layout_stateid_invalid()`, `pnfs_free_lseg_list()`, `pnfs_layoutreturn_free_lsegs()`, `pnfs_layoutreturn_retry_later()`, `pnfs_cleanup_layoutcommit()`, and layout/device/stateid structures.
- State recovery and maintenance are configured through operation tables: reboot recovery, no-grace recovery, migration recovery, renewal, session trunking, and stateid testing/freeing.
- VFS integration happens through inode operation tables and `nfs_v4_clientops`, making this file a dispatch layer between generic NFS/VFS code and protocol-specific NFSv4 RPC implementations.
- Build-time feature gates include `CONFIG_NFS_V4_0`, `CONFIG_NFS_V4_2`, and `CONFIG_NFS_V4_SECURITY_LABEL`.

Risks and subtle points:

- Sequence slots must be freed on all restart/error paths; this chunk explicitly frees slots before retry in layoutget/layoutreturn and during release paths.
- `nfs41_free_stateid()` increments `cl_count` before allocation, but if `kmalloc_obj(*data)` fails, the visible code returns `-ENOMEM` without an obvious matching `nfs_put_client(clp)` in this chunk.
- Async RPC paths rely on callback release functions for credential, inode, layout, and allocation cleanup; ownership rules are easy to break.
- Layout error mapping is protocol-sensitive: `LAYOUTUNAVAILABLE`, `BADLAYOUT`, `LAYOUTTRYLATER`, revoked stateids, and layout stateid invalidation each have distinct retry/fallback semantics.
- `nfs4_proc_layoutcommit()` sets `task_setup_data.flags = RPC_TASK_ASYNC` rather than OR-ing with `RPC_TASK_MOVEABLE` in the async branch, so async layoutcommit does not preserve the initial moveable flag in the visible code.
- `nfs4_layoutreturn_done()` treats some transport/auth errors as successful local cleanup conditions, which is intentional but important when studying data-server cleanup guarantees.
- SECINFO fallback handles deployed-server behavior that violates the spec by returning `NFS4ERR_WRONGSEC` under integrity protection.

Study notes:

- Read this chunk as callback-oriented RPC orchestration rather than direct request/response code: prepare initializes sequence state, done handles protocol/session errors, release owns final cleanup.
- The minor-version ops tables are the main architectural map: they show which functions become active for NFSv4.1 and v4.2.
- pNFS lifecycle here is `LAYOUTGET` acquire, `GETDEVICEINFO` resolve, `LAYOUTCOMMIT` publish writes, and `LAYOUTRETURN` release/recall cleanup.
- Stateid handling is split between validation (`TEST_STATEID`), asynchronous release (`FREE_STATEID`), and matching semantics registered in `nfs_v4_1_minor_ops`.
- The final `nfs_v4_clientops` table is the high-level integration point used by the rest of the NFS client stack to call into this protocol implementation.
