# Research: sources/bpf-next/fs/smb/server/vfs_cache.c

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/vfs_cache.c`
- Purpose: caches and manages open files/inodes, volatile/persistent file IDs, delete-on-close state, durable handle preservation/reconnect, and procfs visibility of open files.
- Important symbols: inode hash table and `struct ksmbd_inode`; global/session file tables using `idr`; `ksmbd_open_fd()` allocates `ksmbd_file` and IDs; lookup helpers `ksmbd_lookup_fd_*()` and `ksmbd_lookup_durable_fd()`; close paths `ksmbd_close_fd()`, `ksmbd_fd_put()`, `__ksmbd_close_fd()`; teardown walker `__close_file_table_ids()`; durable-handle scavenger thread; owner-binding helpers `ksmbd_vfs_copy_durable_owner()` and `ksmbd_vfs_compare_durable_owner()` for reconnect security-context checks.
- Dependencies: VFS helpers, oplock machinery, share/session/user structures, connection refs, server durable-handle config flags, procfs utility functions, and kernel `idr`/kthread/freezer infrastructure.
- Integration role: lifetime authority for ksmbd file handles. It ties together per-session lookup, global durable-handle lookup, inode-level sharing/delete state, and connection statistics.
- Risks: concurrency is intricate around `f_state`, `refcount`, `volatile_id`, and `conn` ownership; durable handle preservation deliberately unpublishes session IDs before mutating `fp`; delayed final close can happen from unrelated walkers; delete-on-close interacts with inode hash lifetime and xattr-backed streams.
- Study notes: key state machine is `FP_NEW -> FP_INITED -> FP_CLOSED`; study `session_fd_check()` and `ksmbd_reopen_durable_fd()` together for reconnect semantics; comments in this file are unusually informative and document race handling directly.
