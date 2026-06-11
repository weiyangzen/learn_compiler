# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/main.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/main.c`
- Purpose: mac80211 ops implementation for MT7601U, covering start/stop, interface and station lifecycle, channel config, RX filter config, BSS changes, scan hooks, key setup, AMPDU actions, and rate-table updates.
- Important symbols/integration: `mt7601u_ops`, `mt7601u_start/stop`, `mt7601u_add_interface`, `mt7601u_config`, `mt76_configure_filter`, `mt7601u_bss_info_changed`, `mt7601u_sta_add/remove`, `mt7601u_set_key`, `mt76_ampdu_action`; it connects mac80211 events to lower-level helpers in `init.c`, `mac.c`, `phy.c`, and DMA/TX code. Risks/study notes: only station mode is exposed, WCID allocation is local and capped, scan handling is software-scan only, and several behaviors depend on side effects in shared state like `dev->rxfilter`, `wcid_mask`, and calibration work scheduling.
