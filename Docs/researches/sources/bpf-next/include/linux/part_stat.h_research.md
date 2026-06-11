# Research: sources/bpf-next/include/linux/part_stat.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/part_stat.h`
Purpose: per-CPU block-device statistics helpers and layout. Important symbols are `struct disk_stats`, lock macros (`part_stat_lock/unlock`), aggregation macros (`part_stat_read`, `part_stat_read_accum`), update macros (`part_stat_add/inc/dec/sub`), and inflight/local counter helpers. Dependencies include `blkdev.h` and `asm/local.h`; integration role is block-layer accounting for partitions and whole-disk propagation. Risks/study notes: mutation macros require preemption-disabled sections, partition updates mirror into the whole device, and `part_stat_set_all()` bluntly `memset`s per-CPU stats.
