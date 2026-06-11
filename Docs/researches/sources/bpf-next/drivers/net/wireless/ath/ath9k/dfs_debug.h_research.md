# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/dfs_debug.h

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/dfs_debug.h`
Defines `struct ath_dfs_stats`, the `DFS_STAT_INC` macro, and the debugfs init declaration under `CONFIG_ATH9K_DFS_DEBUGFS`. The structure is the per-wiphy accounting schema for raw pulses, discards, processed pulses, and radar detections. It integrates low-level DFS processing with `debug.c`’s aggregated debug statistics. Study note: this header makes DFS accounting cheap in the hot path by compiling increments away entirely when DFS debugfs is disabled.
