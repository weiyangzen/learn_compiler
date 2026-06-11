# Research: sources/bpf-next/fs/xfs/xfs_zone_priv.h

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_zone_priv.h`
- Purpose: private zoned-XFS data structures and internal helper prototypes.
- Important symbols: `struct xfs_open_zone`, `struct xfs_zone_info`, bucket count `XFS_ZONE_USED_BUCKETS`, internal APIs for open-zone creation, GC mount/reset, reclaimability checks, and reservation wakeups.
- Dependencies/config: depends on RT groups, RCU, list heads, waitqueues, and task structs.
- Integration role: shared private contract between zoned allocator, GC, and reservation code.
- Risks: field comments define lock ownership precisely; violating them would be easy and dangerous because the same zone state is observed under spinlock, inode ILOCK, and RCU.
- Study notes: read this before `xfs_zone_alloc.c` or `xfs_zone_gc.c`; it captures the concurrency model.
