# Research: sources/bpf-next/fs/xfs/xfs_zone_gc.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_zone_gc.c`
- Purpose: garbage collector for zoned XFS realtime groups, moving live data out of partially used zones and resetting emptied zones.
- Important symbols: GC state structs `xfs_zone_gc_data`, `xfs_gc_bio`, `xfs_zone_gc_iter`; victim selection `xfs_zone_gc_select_victim`; target zone handling `xfs_zone_gc_select_target`; chunk pipeline `xfs_zone_gc_start_chunk`, `xfs_zone_gc_write_chunk`, `xfs_zone_gc_finish_chunk`; reset flow `xfs_zone_gc_reset_sync`, `xfs_zone_gc_reset_zones`; thread main `xfs_zoned_gcd`.
- Dependencies/config: depends on RT rmap queries, scratch folios, biosets, reserved free-space pools, zone reset/discard ops, inode layout breakage, and zoned allocator accounting/wakeup helpers.
- Integration role: background reclamation engine that makes sequential-zone allocation sustainable. It cooperates with `xfs_zone_alloc.c` via reclaim buckets, reserved GC target zones, and reset queues.
- Risks: correctness depends on speculative-copy/remap ordering; chunk remap must tolerate concurrent user writes and relies on later mapping validation; GC intentionally does not support reflinked data; target-zone reserved-space accounting is manually adjusted under `m_sb_lock`.
- Study notes: the pipeline is read victim extent -> buffer in scratch ring -> write to target zone -> on completion remap inode -> eventually reset victim zone. Comments explain deadlock avoidance and why GC reserves its own space.
