# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_dfs.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_dfs.h`
Purpose: DFS constants and data structures shared by the DFS engine. Important symbols: timing thresholds (`MT_DFS_SW_TIMEOUT`, `MT_DFS_SEQUENCE_TH`), event extraction macros, `struct mt76x02_dfs_event_rb`, `struct mt76x02_dfs_sequence`, and `struct mt76x02_dfs_pattern_detector`. Dependencies/integration: included by `mt76x02.h` and consumed by DFS init/tasklet/debugfs paths. Risks/study notes: ring-buffer sizing and PRI thresholds are core ABI-like assumptions for the detector, and engine mapping is encoded by macros that only distinguish engines 0 and 2 from the event register format.
