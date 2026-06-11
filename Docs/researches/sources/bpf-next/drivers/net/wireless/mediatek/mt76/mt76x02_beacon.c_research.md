# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_beacon.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_beacon.c`
Purpose: common beacon SRAM layout and buffered broadcast handling for mt76x02 devices. Important symbols: `mt76x02_set_beacon_offsets`, `mt76x02_write_beacon`, `mt76x02_mac_set_beacon_enable`, `mt76x02_resync_beacon_timer`, `mt76x02_enqueue_buffered_bc`; USB vs MMIO beacon writing differs to avoid copies on USB. Dependencies/integration: driven by per-bus `beacon_ops`, mac80211 beacon generators (`ieee80211_beacon_get`, `ieee80211_get_buffered_bc`), and hardware registers like `MT_BCN_OFFSET`/`MT_BEACON_TIME_CFG`. Risks/study notes: slot sizing is strict, hang detection increments on first beacon slot use, and TBTT resync intentionally perturbs interval every 63/64 ticks to counter timer drift.
