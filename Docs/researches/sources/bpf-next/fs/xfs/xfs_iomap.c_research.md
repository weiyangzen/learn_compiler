# Research: sources/bpf-next/fs/xfs/xfs_iomap.c

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_iomap.c`
- Purpose: XFS-to-iomap translation and allocation engine for reads, buffered writes, direct I/O, DAX, reflink/COW, zeroing, truncate-page handling, zoned realtime writes, and atomic-write support.
- Important symbols: `xfs_iomap_inode_sequence` and `xfs_iomap_valid` implement extent-sequence cookies for stale map invalidation; `xfs_bmbt_to_iomap` converts XFS extent records to `struct iomap`; `xfs_direct_write_iomap_begin`, `xfs_buffered_write_iomap_begin`, `xfs_read_iomap_begin`, `xfs_seek_iomap_begin`, and `xfs_xattr_iomap_begin` are the major iomap entrypoints.
- Integration/dependencies: deeply tied to bmap/extent trees, quota, reflink/COW, DAX, zoned allocation, RT groups, inode log items, and iomap core APIs. It also exports `xfs_zero_range` and `xfs_truncate_page`, which higher-level setattr code uses.
- Risks: this file is lock- and state-heavy. It drops and reacquires inode locks around allocation/conversion, reserves delayed allocation and quota state manually, and must preserve correctness across NOWAIT, OVERWRITE_ONLY, DAX, and reflink cases. The corruption checks for invalid startblock/block-zero access are important because they mark forks sick.
- Study notes: delayed allocation handling is split between sizing/throttling (`xfs_iomap_prealloc_size`, quota/free-space throttles) and insertion/merge logic (`xfs_bmap_add_extent_hole_delay`, `xfs_bmapi_reserve_delalloc`). Atomic writes have two distinct models: hardware single-extent atomic BIOs and software COW-based atomicity.
