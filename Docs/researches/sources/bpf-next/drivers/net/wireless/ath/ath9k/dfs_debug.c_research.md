# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/dfs_debug.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/dfs_debug.c`
Adds debugfs support for DFS statistics and a manual radar simulation trigger. Main symbols are `read_file_dfs`, `write_file_dfs`, `write_file_simulate_radar`, and `ath9k_dfs_init_debug`; it also snapshots detector pool stats through `get_stats`. It depends on the driver’s DFS detector object, `ath_dfs_stats`, and debugfs; integration-wise it exposes both per-device pulse/radar counters and detector-global pool metrics to developers. Risks are mostly operational: stats reset is gated only by a magic number, and `dfs_simulate_radar` forces `ieee80211_radar_detected()` unconditionally.
