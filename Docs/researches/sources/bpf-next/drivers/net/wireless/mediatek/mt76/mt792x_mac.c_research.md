# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_mac.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_mac.c`
Purpose: shared MAC-side periodic work, timing setup, MIB/stat collection, RX WCID resolution, assoc RSSI tracking, channel busy accounting, reset scheduling, and PM work items.

Important symbols/configuration: `mt792x_mac_work()` watchdog; `mt792x_mac_set_timeing()` adjusts SIFS/slot/timeout based on band and coverage class; `mt792x_mac_update_mib_stats()` accumulates tx/rx/beamforming/AMSDU/AMPDU counters; `mt792x_update_channel()` fills survey airtime; `mt792x_pm_wake_work()` and `mt792x_pm_power_save_work()` control PM transitions.

Dependencies/integration: consumes register definitions from `mt792x_regs.h`, shared PM helpers, and mt76 survey/stat frameworks. It is the main place where hardware counters become mac80211-visible statistics.

Risks/study notes: stats are cumulative software accumulators built from read-to-clear or read-once hardware counters, so call cadence matters. Reset scheduling is intentionally deferred through workqueue and blocked during suspend/full reset.
