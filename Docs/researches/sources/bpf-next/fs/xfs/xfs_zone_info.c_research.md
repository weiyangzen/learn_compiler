# Research: sources/bpf-next/fs/xfs/xfs_zone_info.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_zone_info.c`
- Purpose: seq_file reporting for zoned XFS internal state.
- Important symbols: `xfs_zoned_show_stats`, `xfs_show_open_zone`, `xfs_show_full_zone_used_distribution`, write-hint string helpers.
- Dependencies/config: depends on `struct xfs_zone_info`, open-zone list, freecounter helpers, and `xfs_zoned_need_gc`.
- Integration role: observability/debug surface for runtime zoned allocator and GC state.
- Risks: stats are lock-snapshots, not globally atomic; bucket distribution only covers “fully written but reclaimable” zones plus a derived full count.
- Study notes: good quick entrypoint to understand allocator state variables and what operators can inspect.
