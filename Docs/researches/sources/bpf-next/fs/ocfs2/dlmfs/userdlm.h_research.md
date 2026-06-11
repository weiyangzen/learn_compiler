# Research: sources/bpf-next/fs/ocfs2/dlmfs/userdlm.h

Source group: `group-003642-44d72cbff43a`
Grouped report: `Docs/researches/groups/group-003642-44d72cbff43a_research.md`

## `sources/bpf-next/fs/ocfs2/dlmfs/userdlm.h`
- Purpose: header for the `dlmfs` userspace-locking shim, defining its private data structures, flag bits, and exported helper APIs.
- Important symbols: `USER_LOCK_*` flag bits encode attachment, busy state, blocked/downconvert-needed state, teardown, workqueue enqueuing, and in-cancel state. `USER_DLM_LOCK_ID_MAX_LEN` fixes the user-visible lock name length at 32 bytes. `DLMFS_MAGIC` identifies the filesystem type.
- Core structs: `struct user_lock_res` stores the local synchronization state, holder counts, `ocfs2_dlm_lksb`, requested/blocking levels, waitqueue, and async work item. `struct dlmfs_inode_private` embeds the VFS inode plus either a cluster connection (`ip_conn`) for directories or a `user_lock_res`/parent reference for files. `struct dlmfs_filp_private` remembers the lock level acquired at open.
- Exported interface: declares init/destroy, cluster lock/unlock, LVB read/write, register/unregister, and protocol setup helpers, plus the global `user_dlm_worker`.
- Integration role: this header is the contract between `dlmfs.c` and `userdlm.c`; it also couples the VFS inode to OCFS2 DLM state through `DLMFS_I()`.
- Risks/study notes: lock names, flag semantics, and level accounting are ABI-relevant for the small `dlmfs` subsystem. The embedded inode/private-layout pattern means lifetime bugs here would affect both VFS teardown and asynchronous lock work.
