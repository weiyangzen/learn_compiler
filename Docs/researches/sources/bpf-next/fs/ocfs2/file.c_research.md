# Research: sources/bpf-next/fs/ocfs2/file.c

Source group: `group-003643-4aa65ffcfd6e`
Grouped report: `Docs/researches/groups/group-003643-4aa65ffcfd6e_research.md`

## `sources/bpf-next/fs/ocfs2/file.c`
- Purpose: primary file/dir VFS operations implementation: open/release, read/write iterators, sync, setattr/getattr/permission, truncate/extend/zeroing, fallocate/punch-hole, remap/reflink, and llseek/seek-hole/data.
- Important symbols/configuration: `struct ocfs2_file_private` allocation is initialized in `ocfs2_init_file_private()` and carries the flock lock resource. `ocfs2_setattr()` is the central metadata-change path. `ocfs2_prepare_inode_for_write()` coordinates cluster locks, `ip_alloc_sem`, suid/sgid stripping, and CoW for refcounted extents. File op tables are split into plock and no-plock variants (`ocfs2_fops`, `ocfs2_fops_no_plocks`, etc.).
- Dependencies: depends on nearly every local subsystem shown here: DLM glue, extent mapping, journal, allocators, reflink/refcount, ACL/quota, mmap/aops, ioctl/locks, and generic VFS helpers. It also respects OCFS2 mount/emergency/coherency modes.
- Integration role: this is the main boundary between VFS and OCFS2 cluster-aware semantics. It translates Linux file operations into the correct combination of cluster RW locks, inode locks, allocation semaphore usage, journal transactions, and pagecache invalidation.
- Risks and study notes: lock ordering is the main challenge. Common sequences are `inode_lock` -> cluster `rw_lock` -> cluster inode lock -> `ip_alloc_sem`, with special recursive-lock avoidance through `ocfs2_inode_lock_tracker()`. The write path distinguishes buffered vs direct IO, full vs buffered coherency, and NOWAIT behavior; those branches are worth tracing carefully because they decide when locks may be dropped asynchronously via DIO completion.
