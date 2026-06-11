# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mac.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mac.c`
- Purpose: MT7601U MAC-layer helpers for address programming, RX parsing, TX status decoding/reporting, protection/preamble/TSF configuration, WCID/key programming, and periodic MAC stats work.
- Important symbols/integration: `mt7601u_set_macaddr`, `mt76_mac_process_rx`, `mt7601u_mac_fetch_tx_status`, `mt76_send_tx_status`, `mt7601u_mac_set_protection`, `mt7601u_mac_work`, `mt7601u_mac_wcid_setup`, `mt76_mac_wcid_set_key`, `mt76_mac_shared_key_setup`; depends on `mac.h`, EEPROM-derived settings, trace hooks, and mac80211 rate/status structs. Risks/study notes: RX parsing infers hardware semantics from undocumented fields, beacon RSSI/freq tracking piggybacks on receive path, and key/WCID programming is register-level state that must stay consistent with `main.c` station lifecycle.
