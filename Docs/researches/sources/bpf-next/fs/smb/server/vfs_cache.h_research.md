# Research: sources/bpf-next/fs/smb/server/vfs_cache.h

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/vfs_cache.h`
- Purpose: declarations and core structs for ksmbd open-file/inode caching.
- Important symbols/configuration: Windows generic permission constants; `struct ksmbd_lock`, `stream`, `ksmbd_inode`, `durable_owner`, and `ksmbd_file`; file state enum `FP_NEW/FP_INITED/FP_CLOSED`; helpers `has_file_id()` and `ksmbd_stream_fd()`.
- Dependencies: VFS helpers, share config, workqueue/idr/kernel sync primitives.
- Integration role: shared data-model header for open-file tracking across VFS, oplock, SMB command, and durable-handle code.
- Risks: `ksmbd_file` mixes transport/session state, locking state, reconnect metadata, stream state, and directory enumeration scratch space, so partial initialization bugs are easy to introduce.
- Study notes: read this before `vfs_cache.c`; it gives the object model for almost every file-operation path in ksmbd.
