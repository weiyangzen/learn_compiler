# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/wlan_cfg.c

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/wlan_cfg.c`
- Purpose: builds and parses firmware WID configuration messages, stores latest response values, and dispatches async firmware indications to higher layers.
- Important symbols: setter helpers `wilc_wlan_cfg_set_{byte,hword,word,str,bin}`, getters `wilc_wlan_cfg_get_wid/get_val`, parsers `wilc_wlan_parse_response_frame`, `wilc_wlan_parse_info_frame`, dispatcher `wilc_wlan_cfg_indicate_rx`, init/deinit for cached config tables.
- Dependencies/integration: depends on WID definitions from `wlan_if.h`, frame limits from `wlan.h`, and external async handlers `wilc_gnrl_async_info_received`, `wilc_network_info_received`, `wilc_scan_complete_received`.
- Risks/study notes: WID type decoding uses `FIELD_GET(WILC_WID_TYPE, id)` and custom enum values rather than `enum wid_type` names directly; response parsing trusts buffer format and uses length checks but bails out silently on malformed frames.
