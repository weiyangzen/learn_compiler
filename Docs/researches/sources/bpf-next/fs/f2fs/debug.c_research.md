# Research: sources/bpf-next/fs/f2fs/debug.c

Source group: `group-003577-10a444fc112f`
Grouped report: `Docs/researches/groups/group-003577-10a444fc112f_research.md`

## `sources/bpf-next/fs/f2fs/debug.c`
- Purpose: collects and exposes runtime F2FS statistics, mainly via `debugfs`, including allocation state, dirty/writeback counters, GC/CP activity, extent-cache hit rates, multidevice usage, and estimated memory footprint.
- Important symbols: `f2fs_update_sit_info()`, `update_general_status()`, `update_multidevice_stats()`, `update_mem_info()`, `stat_show()`, `f2fs_build_stats()`, `f2fs_destroy_stats()`, `f2fs_create_root_stats()`, `f2fs_destroy_root_stats()`.
- Configuration: `CONFIG_DEBUG_FS` gates the `debugfs` interface and the large formatted `status` dump; without it, stats structures still exist but filesystem-visible reporting is absent.
- Dependencies: reads live state from SIT/NAT/segment managers, current segment metadata, checkpoint/discard/flush controllers, inode counters, extent-tree counters, and mapping page counts. It depends on many counters being maintained elsewhere rather than computing them from scratch.
- Integration role: diagnostic-only surface for operators and developers. `f2fs_build_stats()` initializes per-superblock stats and resets relevant counters; `stat_show()` snapshots many subsystems under `f2fs_stat_lock` and formats them for `/sys/kernel/debug/f2fs/status`.
- Notable implementation detail: memory accounting is approximate and mixes static structure sizing with live cache/page counts; it is useful for trend inspection, not precise allocator telemetry. Multidevice stats split segment/section states per device range.
- Risks: stats are only as accurate as the backing counters and can race with ongoing activity, so output is observational rather than transactional. The monolithic `stat_show()` touches many subsystems under a global lock, which is acceptable for debugging but worth noting when extending it.
- Study notes: start with `update_general_status()` because it defines the semantic meaning of most reported fields, then read `stat_show()` to see how those fields are presented and grouped.
