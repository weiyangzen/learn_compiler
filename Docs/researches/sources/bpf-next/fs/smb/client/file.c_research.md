# Research: sources/bpf-next/fs/smb/client/file.c

Source group: `group-003661-5d321b492582`
Grouped report: `Docs/researches/groups/group-003661-5d321b492582_research.md`

## `sources/bpf-next/fs/smb/client/file.c`
Purpose: core CIFS/SMB client file-operation implementation. This file bridges Linux VFS/netfs entry points to SMB server ops for open/close, buffered and unbuffered I/O, oplock/lease handling, deferred close, byte-range locking, fsync/flush, mmap prep, swapfile support, and FSCACHE invalidation.

Important symbols and configuration:
- `cifs_req_ops`: registers CIFS with netfs (`prepare_read/write`, `issue_read/write`, `begin_writeback`, `invalidate_cache`, lifecycle hooks). This is the main integration point for netfs-backed I/O.
- `cifs_prepare_read/write()` and `cifs_issue_read/write()`: allocate SMB credits, negotiate `rsize`/`wsize` lazily via `cifs_negotiate_rsize/wsize()`, select a channel, and dispatch async SMB ops through `server->ops`.
- `cifs_open()`, `cifs_nt_open()`, `cifs_reopen_file()`, `cifs_close()`: manage open-handle acquisition, cached handle reuse, reconnect reopen, deferred close, and fscache invalidation on direct I/O writes.
- `cifs_new_fileinfo()`, `cifsFileInfo_get/put()`, `_cifsFileInfo_put()`: refcount and teardown machinery for `struct cifsFileInfo`, including pending-open tracking, oplock-break synchronization, and asynchronous server close retry.
- Locking path: `cifs_lock()`, `cifs_flock()`, `cifs_getlk()`, `cifs_setlk()`, `cifs_find_lock_conflict()`, `cifs_push_locks()`. Dual behavior exists for POSIX locks under `CONFIG_CIFS_ALLOW_INSECURE_LEGACY` versus mandatory-style SMB locks.
- `cifs_addr_ops`/`cifs_addr_ops_smallbuf`, `cifs_file_vm_ops`: exported VFS address-space and mmap behavior; swap support is wired through `swap_activate`, `swap_rw`, `swap_deactivate`.
- Feature gates: `CONFIG_CIFS_ALLOW_INSECURE_LEGACY` enables POSIX open/locking paths; `CONFIG_CIFS_SMB_DIRECT` adds RDMA segment sizing and MR deregistration.

Dependencies:
- Heavy dependence on `server->ops` dispatch table for protocol-version-specific behavior: open/close, async I/O, lock ops, lease keys, flush, inode refresh, oplock downgrade/ack.
- Uses `netfs` for request orchestration and page-cache integration, `fscache` for cache invalidation/use, and CIFS superblock/context flags from `fs_context.h`.
- Synchronization spans inode/tcon/file locks: `open_file_lock`, `file_info_lock`, `lock_sem`, `fh_mutex`, workqueues, and delayed work.

Integration role:
- This is the execution layer beneath the filesystem’s VFS file ops. Mount-time policy from `smb3_fs_context` and derived mount flags directly affects behavior here: strict/direct I/O, pid forwarding, mandatory locking mode, deferred close timeout, fscache usage, multichannel credit sizing, and handle semantics.
- Reconnect robustness is centered here: invalid handles are marked, reopened lazily on demand, and persistent handles can be batch reopened by `cifs_reopen_persistent_handles()`.

Risks:
- Concurrency is intricate: refcounting, list membership, workqueue offload, oplock breaks, and reconnect reopen all interact. Ordering bugs here would likely become UAF, leaked credits, stale handle reuse, or missed oplock acks.
- Locking semantics are split between cached local state and server round-trips; `can_cache_brlcks` transitions are especially subtle during reconnect/oplock-break paths.
- Deferred close and cached-handle reuse improve performance but raise correctness risk around stale state, pending delete, hardlink path conflicts, and cache invalidation.
- Several paths special-case direct I/O, strict cache mode, and FSCACHE; incorrect invalidation can expose stale reads or wrong EOF handling.

Study notes:
- Read this around the lifecycle of `struct cifsFileInfo` first; most behavior pivots on that object.
- Follow `server->ops` calls as protocol abstraction boundaries; that is where SMB1/2/3 differences leave this file.
- The netfs hooks near the top and address-space ops near the bottom are the cleanest map of read/write data flow.
- Oplock-break handling (`cifs_oplock_break`) is central for understanding cache transitions, lock push, and deferred close cancellation.
