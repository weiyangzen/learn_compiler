# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/sta.c

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/sta.c`
- Largest behavioral file in this subset: implements most mac80211 operations, join/unjoin flow, association/BSS updates, key install/remove, AP-mode station/power-save handling, beacon/template management, SDD parsing, filtering, multicast buffering, and WSM event processing.
- Key public mac80211 entry points are `cw1200_start/stop`, interface add/remove/change, `cw1200_config`, `cw1200_bss_info_changed`, `cw1200_set_key`, `cw1200_conf_tx`, `cw1200_flush`, `cw1200_prepare_multicast`, `cw1200_sta_add/remove/notify`, `cw1200_set_tim`, and `cw1200_ampdu_action`.
- Important internal flows are `cw1200_setup_mac()` for SDD/configuration upload, `cw1200_do_join()` / `cw1200_do_unjoin()` for STA association state, `cw1200_update_filtering()` for RX/beacon/BSSID/multicast policy, and the AP helpers that upload beacon/PS-Poll/NULL templates and manage DTIM multicast delivery.
- Depends broadly on WSM command helpers, queue APIs, scan/PM/BH helpers, firmware/SDD constants, mac80211 management frame builders, and cfg80211 BSS lookup.
- Integration role: this file is the main policy layer between mac80211 state changes and firmware commands, spanning both STA and AP/P2P behavior.
- Risks/study notes: it is dense with firmware-specific workarounds and async work/timer interactions. SDD parsing is a simple TLV walk with only two element types recognized. Key programming packs multiple cipher formats directly into firmware structs, so structure layout compatibility matters.
