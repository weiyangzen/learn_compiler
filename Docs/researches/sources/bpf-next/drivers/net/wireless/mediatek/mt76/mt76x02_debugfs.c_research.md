# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_debugfs.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_debugfs.c`
Purpose: debugfs exposure for AMPDU stats, TX power, DFS stats, AGC state, and EDCCA control. Important symbols: `mt76x02_ampdu_stat_show`, `mt76x02_dfs_stat_show`, `mt76_edcca_set/get`, `mt76x02_init_debugfs`; EDCCA writes toggle `dev->ed_monitor_enabled` and reinitialize EDCCA only for ETSI DFS region. Dependencies/integration: uses debugfs/seq_file helpers, fields stored in `struct mt76x02_dev`, and shared `mt76_register_debugfs` infrastructure. Risks/study notes: debugfs mutates live radio behavior under the device mutex, outputs are snapshots rather than latched counters, and EDCCA semantics depend on regulatory state outside this file.
