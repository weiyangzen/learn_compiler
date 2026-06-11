# Research: sources/bpf-next/fs/xfs/xfs_inode.c

Source group: `group-003702-44c0f28cc1f0`
Grouped report: `Docs/researches/groups/group-003702-44c0f28cc1f0_research.md`

## `sources/bpf-next/fs/xfs/xfs_inode.c`
- Purpose: core inode operations and locking: inode lock helpers, namespace ops (`lookup/create/link/remove/rename`), inode creation, inactive/free paths, truncate/free-space teardown, cluster flush, unlinked-list reload, layout-breaking, and a range of utility helpers.
- Important symbols/config: lock primitives `xfs_ilock`, `xfs_ilock_nowait`, `xfs_iunlock`, `xfs_lock_inodes`, `xfs_lock_two_inodes`; lifecycle paths `xfs_icreate`, `xfs_inactive`, `xfs_ifree`, `xfs_iflush_cluster`, `xfs_inode_reload_unlinked*`; namespace ops `xfs_create`, `xfs_create_tmpfile`, `xfs_link`, `xfs_remove`, `xfs_rename`; remap/layout helpers `xfs_ilock2_io_mmap`, `xfs_break_layouts`, `xfs_break_dax_layouts`.
- Dependencies/integration/risks: this file sits at the center of VFS/XFS integration and touches transactions, directory code, quota, reflink, AGI/AGF ordering, inode logging, DAX/layout leases, and online health marking. Main study risk is lock ordering: comments explicitly explain `IOLOCK -> MMAPLOCK -> ILOCK`, AGI-before-AGF, and inode-cluster-buffer interactions; rename/remove/free paths are especially sensitive because they mix directory updates, unlinked-list handling, and transaction roll/commit behavior.
