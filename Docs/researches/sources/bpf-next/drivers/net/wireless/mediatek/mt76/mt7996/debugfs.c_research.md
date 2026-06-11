# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/debugfs.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/debugfs.c`
Purpose: MT7996 debugfs surface for recovery testing, firmware logging, queue/state inspection, radar emulation, TWT stats, RF register access, and per-station fixed-rate injection.

Important symbols/configuration: writable toggles for implicit TXBF and WM/WA firmware logging; `sys_recovery` debugfs node triggers SER levels or firmware assert; relayfs-backed binary firmware log capture; queue and tx-stat readers; `radar_trigger` and `rdd_monitor`; per-link `fixed_rate` parser for direct rate control.

Dependencies/integration: depends on many MT7996 MCU/MAC helpers, `relay`, cfg80211 DFS helpers, and debugfs/mac80211 debugfs integration.

Risks/study notes: several knobs are explicitly dangerous (`sys_recovery`, forced radar, firmware crash, fixed rate). This file is excellent for feature discovery because it exposes many hidden MCU control paths not obvious from datapath code alone.
