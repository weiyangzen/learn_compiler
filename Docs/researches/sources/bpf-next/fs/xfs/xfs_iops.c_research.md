# Research: sources/bpf-next/fs/xfs/xfs_iops.c

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_iops.c`
- Purpose: VFS inode-operations implementation for XFS, including create/lookup/link/unlink/symlink/rename, getattr/setattr, ACL/security xattr setup, tmpfile, fiemap, lazytime updates, and inode/i_ops initialization.
- Important symbols: `xfs_generic_create` is the main creation path; `xfs_vn_getattr` reports XFS-specific statx data including DIO alignment and atomic-write capabilities; `xfs_setattr_nonsize` and `xfs_vn_setattr_size` split non-size vs size-changing updates; `xfs_setup_inode`, `xfs_setup_iops`, and `xfs_diflags_to_iflags` initialize VFS-visible inode state.
- Integration/dependencies: integrates ACL/security hooks, iomap zero/truncate/fiemap support, quota/chown flows, xattr/fileattr support, XFS file/dir/symlink ops tables, and DAX/realtime device behavior.
- Risks: creation error unwinding is subtle because ACL/security initialization can fail after inode allocation. Size changes zero/truncate pagecache outside the transaction, then log `i_disk_size` before freeing extents to avoid stale-data exposure after crash. DAX enablement is intentionally one-way at inode setup time.
- Study notes: `xfs_create_need_xattr` is a performance/transaction-shaping heuristic that tries to create an attr fork early if ACL or LSM xattrs are likely. Metadata inodes are marked private in `xfs_setup_inode` so VFS/LSM layers do not treat them like normal files.
