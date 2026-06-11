# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/hif.c

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/hif.c`
- Purpose: host interface engine that serializes cfg80211/netdev requests into WID config packets, manages asynchronous firmware events, timers, and per-VIF connection/scan/remain-on-channel state.
- Important symbols: `struct host_if_msg` work items, `wilc_scan()`, `wilc_set_join_req()`, `wilc_disconnect()`, `wilc_parse_join_bss_param()`, timer callbacks, and event receivers `wilc_network_info_received()`, `wilc_gnrl_async_info_received()`, `wilc_scan_complete_received()`.
- Integration role: central bridge between upper layers (`cfg80211.c`, `netdev.c`) and lower firmware transport (`wilc_send_config_pkt`, `wlan_cfg`/`wlan` code not shown). Uses ordered workqueue to avoid doing policy/state transitions in interrupt or timer context.
- Risks: many ownership transitions on `req_ies`, `resp_ies`, `join_params`, and async work messages; several state machines depend on precise `hif_state` transitions; firmware event routing uses VIF IDs encoded in frame tails, so malformed input could misroute work.
- Study notes: WID lists are the real firmware command vocabulary; `wilc_parse_join_bss_param()` is the key serializer from cfg80211 BSS representation to firmware join payload.
