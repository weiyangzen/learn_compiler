# Research: sources/bpf-next/fs/xfs/xfs_bmap_util.c

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_bmap_util.c`
- Purpose: mixed bag of extent/block utility routines: fsblock-to-daddr conversion, zeroing, extent counting, `getbmap`, delayed-allocation punching, EOF block cleanup, preallocate/punch/collapse/insert file-space operations, and extent swapping/defrag support.
- Important symbols: `xfs_fsb_to_db`, `xfs_zero_extent`, `xfs_bmap_count_blocks`, `xfs_getbmap`, `xfs_bmap_punch_delalloc_range`, `xfs_can_free_eofblocks`, `xfs_free_eofblocks`, `xfs_alloc_file_space`, `xfs_free_file_space`, `xfs_collapse_file_space`, `xfs_insert_file_space`, `xfs_swap_extents`.
- Dependencies: bmap and iext APIs, transactions, quota attachment, reflink/COW cancellation, page-cache flush/invalidate, realtime/zoned allocation helpers, defer framework, rmap-enabled swap path.
- Integration role: core inode extent-manipulation support used by fallocate/punch-hole/collapse-range/insert-range/ioctl defrag paths and internal cleanup.
- Risks: many paths assume exact locking (`IOLOCK_EXCL`, `MMAPLOCK_EXCL`, `ILOCK_EXCL`) and stable DIO state; `getbmap` semantics vary by fork and flags; swapext has many format/reflink/quota/timestamp invariants; rmap-based swapping is transactionally complex and can roll many times.
- Study notes: there are two very different swap strategies: whole-fork swap without rmap, and extent-by-extent remap with rmap. The latter is much more stateful.
