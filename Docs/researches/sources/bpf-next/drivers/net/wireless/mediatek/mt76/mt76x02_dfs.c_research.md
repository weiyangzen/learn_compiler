# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_dfs.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_dfs.c`
Purpose: DFS radar detection implementation, combining hardware pulse checks with a software event/sequence detector and regulatory-domain-specific programming. Important symbols: radar spec tables, `mt76x02_dfs_tasklet`, `mt76x02_dfs_add_events`, `mt76x02_dfs_check_hw_pulse`, `mt76x02_dfs_set_bbp_params`, `mt76x02_dfs_set_domain`. Dependencies/integration: consumes `mt76x02_dfs.h` structures/constants, BBP/IBI/DFS registers, mac80211 radar notifications, and the device tasklet/IRQ path from MMIO code. Risks/study notes: behavior is highly region- and bandwidth-dependent, sequence pool management is manual, timestamp wrap/regression resets the detector, and false positives/negatives hinge on tuning margins and event windows.
