# Research: sources/bpf-next/net/mac80211/link.c

Source group: `group-004091-9f515c90574b`
Grouped report: `Docs/researches/groups/group-004091-9f515c90574b_research.md`

## `sources/bpf-next/net/mac80211/link.c`
- Purpose: MLO link management for `ieee80211_sub_if_data`, including allocation/removal of per-link objects, AP_VLAN link mirroring, valid/dormant/active bitmap maintenance, and synchronous/asynchronous active-link switching.
- Important symbols: `ieee80211_link_init()` / `ieee80211_link_stop()` set up or tear down one `ieee80211_link_data`; `ieee80211_vif_set_links()` and its worker `ieee80211_vif_update_links()` add/remove valid links; `_ieee80211_set_active_links()` and exported `ieee80211_set_active_links()` change the active subset for station MLO; `ieee80211_update_apvlan_links()` keeps AP_VLANs aligned with their AP parent.
- Dependencies/integration: calls into driver ops (`drv_change_vif_links`, `drv_change_sta_links`, `drv_can_activate_links`), into `key.c` (`ieee80211_remove_link_keys`, `ieee80211_key_switch_links`), into debugfs link helpers, and into station/channel code for TDLS teardown, channel assignment, and aggregate recalculation.
- State model: `valid_links` says which links exist, `dormant_links` says which valid links are unusable, `active_links` says which links are currently enabled in hardware. AP/AP_VLAN force all valid links active; station mode allows a controlled active subset.
- Risks: rollback is imperfect once teardown has progressed, which the code comments acknowledge. Active-link switching is deliberately staged: driver VIF update, channel release/use, station link updates, key switch, then link-info notifications. Failures here can leave software depending on driver recovery.
- Study notes: watch the deflink special case. When `valid_links == 0`, mac80211 reuses `deflink`/`vif.bss_conf`; when real links exist, separate allocations back `sdata->link[]` and `vif.link_conf[]`.
