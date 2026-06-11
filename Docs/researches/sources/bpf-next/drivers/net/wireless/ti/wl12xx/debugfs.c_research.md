# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/debugfs.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/debugfs.c`
- Purpose: publishes wl12xx firmware statistics into debugfs using wlcore helper macros.
- Important symbols/config: repeated `WL12XX_DEBUGFS_FWSTATS_FILE()` instantiations create per-field readers; `wl12xx_debugfs_add_files()` builds the module subdirectory and `fw_stats` tree and registers each stat node.
- Dependencies/integration: depends on `wl12xx_acx_statistics` layout from `acx.h` and generic debugfs helpers from `../wlcore/debugfs.h`.
- Risks/study notes: debugfs exposure is layout-coupled; stale field names or reordered stats would silently misreport firmware counters.
