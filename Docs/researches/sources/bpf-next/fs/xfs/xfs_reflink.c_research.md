# Research: sources/bpf-next/fs/xfs/xfs_reflink.c

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_reflink.c`
- Purpose: XFS reflink and CoW engine: shared-extent detection, CoW reservation/allocation/conversion/cancel/remap, recovery cleanup, remap preparation, reflink flag management, and user-visible unshare/remap behavior.
- Important symbols: shared detection (`xfs_reflink_find_shared`, `xfs_reflink_trim_around_shared`, `xfs_bmap_trim_cow`), CoW staging (`xfs_reflink_allocate_cow`, `xfs_reflink_convert_cow[_locked]`, `xfs_reflink_cancel_cow_*`, `xfs_reflink_end_cow`, `xfs_reflink_end_atomic_cow`), remap path (`xfs_reflink_remap_extent`, `xfs_reflink_remap_blocks`, `xfs_reflink_remap_prep`), flag helpers (`xfs_reflink_set_inode_flag`, `xfs_reflink_clear_inode_flag`, `xfs_reflink_unshare`), and recovery (`xfs_reflink_recover_cow`).
- Configuration/feature branches: quota updates are conditional on `CONFIG_XFS_QUOTA`; realtime inode handling is separated through rtgroup/refcount helpers; DAX vs buffered/direct I/O prep paths diverge; software atomic write limit depends on `xfs_can_sw_atomic_write`.
- Dependencies: bmap/bmbt, refcountbt, deferred frees, quota accounting, iomap/DAX, inode/pagecache flush/unmap helpers, AG/rtgroup space reservations, and mount feature flags like reflink/rmapbt/rtgroups.
- Integration role: this is the main glue between shared extent metadata and write/remap semantics. It relies on refcount updates for shared blocks and quota/rmap correctness for block ownership changes.
- Risks: many paths intentionally unlock/relock or roll transactions while mutating mappings; correctness depends on pagecache/writeback/direct-IO exclusion rules documented in comments; partial extents, delalloc, unwritten, and realtime cases are all distinct.
- Study notes: the large opening comment is the best roadmap. Follow lifecycle order: detect shared -> allocate CoW -> write/convert unwritten -> end CoW remap -> clear reflink flag when no shared extents remain.
