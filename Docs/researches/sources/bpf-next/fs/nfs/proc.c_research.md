# Research: sources/bpf-next/fs/nfs/proc.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs/proc.c`
- Purpose: NFSv2 client RPC glue. This file maps VFS-level inode/file operations to synchronous SunRPC calls and publishes them through `nfs_v2_clientops`, the protocol dispatch table consumed by the generic NFS client.
- Important symbols/configuration: `nfs_proc_get_root/getattr/setattr/lookup/...` build `rpc_message` structs around `nfs_procedures[...]`; `nfs_createdata` packages CREATE/MKDIR/MKNOD request/response state; `nfs_read_done` and `nfs_write_done` finish paged I/O; `nfs_lock_check_bounds` enforces 32-bit NFSv2 lock offsets; `commit_*` handlers `BUG()` because NFSv2 has no COMMIT RPC.
- Dependencies/integration: Relies on `rpc_call_sync`, XDR procedure tables, inode helpers like `nfs_instantiate`, `nfs_add_or_obtain`, `nfs_refresh_inode`, and generic VFS ops tables (`nfs_dir_inode_operations`, `nfs_file_inode_operations`). It is the v2-specific backend behind the generic NFS client state machine.
- Risks/study notes: Many paths assume NFSv2 protocol limitations: 32-bit max file size/lock range, SYMLINK lacking returned attrs, `mknod` piggybacking on CREATE, and no COMMIT/delegation support. Several helpers manually retry with default auth, so auth/client selection matters when studying mount/setup behavior.
