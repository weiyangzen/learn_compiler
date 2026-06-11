# Research: sources/bpf-next/fs/xfs/xfs_reflink.h

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_reflink.h`
- Purpose: reflink/CoW public header for XFS internals.
- Important symbols: `xfs_can_free_cowblocks`, allocation/remap/cancel/end APIs, shared-extent queries, reflink remap prep helpers, `xfs_reflink_supports_rextsize`, `xfs_reflink_max_atomic_cow`.
- Configuration/policy: `xfs_can_free_cowblocks` encodes the safety rule that dirty pages, writeback, or active direct I/O block COW-fork freeing.
- Dependencies: inode state/pagecache tags and many core reflink functions implemented in `xfs_reflink.c`.
- Integration role: declares the reflink surface consumed by bmap, writeback, remap, growfs-rt, and recovery code.
- Risks: the inline `xfs_can_free_cowblocks` is easy to overlook but central to safe reflink-flag clearing and COW cleanup.
- Study notes: use this file as the feature map before diving into `xfs_reflink.c`.
