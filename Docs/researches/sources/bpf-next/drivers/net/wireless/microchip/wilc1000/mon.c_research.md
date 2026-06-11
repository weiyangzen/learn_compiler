# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/mon.c

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/mon.c`
- Purpose: monitor-mode shim that wraps management/data frames with radiotap headers and supports monitor-originated management TX.
- Important symbols: `wilc_wfi_monitor_rx()`, `wilc_wfi_mon_xmit()`, `wilc_wfi_init_mon_interface()`, `wilc_wfi_deinit_mon_interface()`.
- Integration role: used when cfg80211 creates a monitor interface on top of an AP/GO VIF. Management TX goes through `wilc_wlan_txq_add_mgmt_pkt()`, while non-management frames use normal `wilc_mac_xmit()`.
- Risks: management/data classification uses address comparisons and a special deauth+broadcast shortcut; malformed radiotap lengths or unexpected frame layouts can misclassify packets.
