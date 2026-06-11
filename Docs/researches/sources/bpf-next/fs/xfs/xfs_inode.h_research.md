# Research: sources/bpf-next/fs/xfs/xfs_inode.h

Source group: `group-003702-44c0f28cc1f0`
Grouped report: `Docs/researches/groups/group-003702-44c0f28cc1f0_research.md`

## `sources/bpf-next/fs/xfs/xfs_inode.h`
- Purpose: declares the in-core `xfs_inode` layout, inode state flags, lock-class encoding, and many inline helpers used throughout XFS.
- Important symbols/config: `struct xfs_inode` embeds forks, dquots, log item pointer, semaphores/spinlocks, reclaim/inactivation state, unlinked-list pointers, and the VFS inode. Key flag groups are `XFS_ALL_IRECLAIM_FLAGS`, `XFS_IRECLAIM_RESET_FLAGS`, and the lock bitfields/subclass masks (`XFS_IOLOCK_*`, `XFS_MMAPLOCK_*`, `XFS_ILOCK_*`, `XFS_LOCK_SUBCLASS_MASK`).
- Dependencies/integration/risks: this header defines core invariants for most of the code in the subset. The inline helpers show which fields require `i_flags_lock` and how XFS overlays lockdep subclasses into the same `lock_flags` word; that packing is subtle and directly relevant to deadlock analysis.
