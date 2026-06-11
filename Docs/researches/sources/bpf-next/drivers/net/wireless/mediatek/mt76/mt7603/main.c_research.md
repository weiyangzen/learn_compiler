# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/main.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/main.c`
Purpose: MT7603 mac80211 operations table and high-level runtime behavior. It implements start/stop, interface add/remove, channel change, BSS/config/filter updates, station add/remove/PS/key handling, AMPDU actions, rate-table updates, TX entry point, and module registration.

Important symbols/configuration: `mt7603_ops`, `mt7603_start/stop`, `mt7603_set_channel`, `mt7603_config`, `mt7603_bss_info_changed`, `mt7603_sta_add/remove`, `mt7603_set_key`, `mt7603_ampdu_action`, `mt7603_tx`. Dependencies: generic `mt76` helpers (`mt76_sta_state`, `mt76_get_txpower`, `mt76_sw_scan`, `mt76_get_survey`, etc.) plus MT7603 MAC/MCU routines.

Risks/study notes: vif/WCID allocation uses reserved WTBL slots near the top of the table and manually mirrors MAC/BSSID registers, so cleanup symmetry matters. `mt7603_set_key` explicitly rejects unsupported ciphers and per-STA RX GTK for adhoc/mesh, which is a notable functional limitation.
