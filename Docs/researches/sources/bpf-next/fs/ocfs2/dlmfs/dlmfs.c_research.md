# Research: sources/bpf-next/fs/ocfs2/dlmfs/dlmfs.c

Source group: `group-003642-44d72cbff43a`
Grouped report: `Docs/researches/groups/group-003642-44d72cbff43a_research.md`

## `sources/bpf-next/fs/ocfs2/dlmfs/dlmfs.c`
- Purpose: implements `ocfs2_dlmfs`, a minimal virtual filesystem that exposes DLM lock resources as directories/files for userspace. Directories represent lock domains; regular files represent individual lock resources with the file contents mapped to the LVB.
- Important symbols/configuration: `DLMFS_CAPABILITIES` advertises local ABI features (`"bast stackglue"`) via readonly module parameter `capabilities`. `dlmfs_decode_open_flags()` maps `O_RDONLY` to PR, `O_WRONLY|O_RDWR` to EX, and `O_NONBLOCK` to `DLM_LKF_NOQUEUE`. `dlmfs_file_open()` acquires the cluster lock; `dlmfs_file_release()` drops a holder reference.
- VFS behavior: `dlmfs_file_read()` returns the LVB through `user_dlm_read_lvb()`, `dlmfs_file_write()` updates the LVB up to `DLM_LVB_LEN`, `dlmfs_file_poll()` reports `EPOLLIN|EPOLLRDNORM` when a BAST has blocked the lock, and `dlmfs_file_setattr()` refuses size changes so the file remains fixed-size LVB storage.
- Inode/superblock wiring: custom inode cache `dlmfs_inode_cache`, per-inode private struct `dlmfs_inode_private`, and basic super/inode ops (`dlmfs_ops`, `dlmfs_*_inode_operations`). `dlmfs_get_inode()` initializes regular files with `user_dlm_lock_res_init()` and pins the parent inode for teardown ordering.
- Namespace rules: only the root allows `mkdir`; each top-level directory name is validated against `GROUP_NAME_MAX` and registered as an `ocfs2_cluster_connection` through `user_dlm_register()`. File creation rejects names beginning with `$` or exceeding `USER_DLM_LOCK_ID_MAX_LEN`.
- Lifecycle/integration: `dlmfs_evict_inode()` destroys regular-file locks unless already in teardown, and unregisters cluster connections for directory inodes. Module init allocates the inode cache, creates `user_dlm_worker`, sets the locking protocol via `user_dlm_set_locking_protocol()`, and registers the filesystem.
- Risks: ABI is intentionally narrow and fixed-size. Open-time lock acquisition means VFS open errors reflect cluster lock semantics. Teardown paths are sensitive to ordering between file inodes and parent directory connections; the parent inode ref is explicitly retained to ensure lock destruction precedes cluster disconnect.
- Study notes: the file contents are not general file data; they are just the DLM LVB. Poll support is a notable ABI feature because generic poll behavior would otherwise hide it from userspace.
