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
