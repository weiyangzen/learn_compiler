# Research: sources/bpf-next/fs/xfs/xfs_rtalloc.c

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_rtalloc.c`
- Purpose: realtime-space allocator, realtime growfs, rtgroup mount/unmount helpers, realtime superblock/metadata initialization, and free-extent recounting.
- Important symbols: allocation search/update helpers (`xfs_rtany_summary`, `xfs_rtallocate_range`, `xfs_rtallocate_extent_exact/near/size/block`, `xfs_rtallocate_rtgs`, `xfs_bmap_rtalloc`), growfs helpers (`xfs_growfs_rt`, `xfs_growfs_rtg`, `xfs_growfs_rt_bmblock`, `xfs_growfs_check_rtgeom`), mount helpers (`xfs_rtmount_readsb`, `xfs_rtmount_init`, `xfs_rtmount_inodes`, `xfs_rtunmount_inodes`), and recount helper `xfs_rtalloc_reinit_frextents`.
- Configuration/feature branches: `CONFIG_XFS_RT` governs the whole facility; behavior diverges sharply for rtgroups, zoned filesystems, rmapbt/reflink/quota presence, and optional realtime superblock support.
- Dependencies: RT bitmap/summary metadata, rtgroup abstractions, transactions, inode/block mapping, quota and reflink checks, rtrmap/rtrefcount btrees, zone allocator, mount feature flags, and summary-cache buffering.
- Integration role: owns allocation and expansion of the realtime section and coordinates with reflink/quota feature constraints, metadata inode sizing, and superblock counter updates.
- Risks: growfs is multi-stage and partially committed; on error it may need to roll back rtgroup in-memory geometry and cache state. Allocation code mixes summary-cache heuristics, alignment products, busy-extent flushing, and per-rtgroup locking.
- Study notes: separate two concerns while reading: normal allocation (`xfs_bmap_rtalloc` down to `xfs_rtallocate_*`) vs growth/mount (`xfs_growfs_rt*`, `xfs_rtmount_*`). The comments around bitmap block growth and rtgroup behavior are especially useful.
