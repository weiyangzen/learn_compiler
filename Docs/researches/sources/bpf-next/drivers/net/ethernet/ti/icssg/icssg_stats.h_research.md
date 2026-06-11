# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_stats.h

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_stats.h`
- Purpose: defines the shape and exported names of MIIG and firmware PA counters, plus polling cadence.
- Important symbols: `struct miig_stats_regs`, `struct icssg_miig_stats`, `icssg_all_miig_stats[]`, `struct icssg_pa_stats`, `icssg_all_pa_stats[]`, `STATS_TIME_LIMIT_1G_MS`.
- Dependencies: relies on offsets from `offsetof(struct miig_stats_regs, ...)` and PA-stat numeric offsets from `icssg_switch_map.h`.
- Integration role: single source of truth for ethtool-visible statistic names, ordering, and which counters are considered “standard” vs custom.
- Risks: the sequential-offsetof scheme ties correctness to exact struct ordering and 32-bit packing; renaming a stat string breaks `emac_get_stat_by_name()` callers; PA offsets must match firmware-exported memory map exactly.
- Study notes: “standard” flags determine which MIIG stats are hidden from custom ethtool strings because the standard netdev stats path already covers them.
