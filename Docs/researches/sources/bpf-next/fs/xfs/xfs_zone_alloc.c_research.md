# Research: sources/bpf-next/fs/xfs/xfs_zone_alloc.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_zone_alloc.c`
- Purpose: core zoned realtime-space placement engine for XFS, including open-zone lifecycle, zone selection, write submission, mount-time zone discovery, and accounting of reclaimable/free space.
- Important symbols: `struct xfs_open_zone` ref handling, reclaim bucket helpers, `xfs_open_zone`, `xfs_select_zone*`, `xfs_zone_alloc_blocks`, `xfs_zone_alloc_and_submit`, `xfs_zoned_end_io`, `xfs_zone_free_blocks`, mount/unmount paths `xfs_mount_zones` / `xfs_unmount_zones`.
- Dependencies/config: depends on RT groups, rmap inode accounting, iomap ioends, freecounter accounting, GC thread wakeups, block-zone queries, and zone-private structures in `xfs_zone_priv.h`.
- Integration role: sits between buffered/direct writeback machinery and zoned RT allocation policy. It chooses where data lands, preserves sequential-write rules, updates rmap “used blocks”, and initializes the entire zoned allocator view at mount.
- Risks: concurrency is split across multiple domains (`zi_open_zones_lock`, `oz_alloc_lock`, rmap inode ILOCK, RCU on cached zones); mount-time reconstruction of write pointers on conventional zones is heuristic; racing data writes vs GC remap are handled best-effort by `old_startblock` checks.
- Study notes: read in three passes: zone state/accounting, runtime selection/allocation, mount-time reconstruction. `xfs_zoned_pack_tight` and hint scoring define placement heuristics.
