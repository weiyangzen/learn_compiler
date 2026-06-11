# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/scan.c

Source group: `group-002829-371b2817acf4`
Grouped report: `Docs/researches/groups/group-002829-371b2817acf4_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/scan.c`
- Purpose: scan orchestration and scan-response parsing for mwifiex, including security compatibility checks, scan command/TLV construction, legacy and extended scan response handling, background scan configuration, and current-BSS beacon preservation.
- Important symbols/configuration: scan sizing limits such as `MWIFIEX_MAX_CHANNELS_PER_SPECIFIC_SCAN`, `MWIFIEX_DEF_CHANNELS_PER_SCAN_CMD`, and `MAX_SCAN_CFG_ALLOC`; WPA/RSN cipher OUIs in `mwifiex_wpa_oui` / `mwifiex_rsn_oui`; `union mwifiex_scan_cmd_config_tlv` as the temporary build buffer for outbound scan commands.
- Scan build path: `mwifiex_config_scan()` assembles TLVs for SSIDs, BSSID filters, channel gaps, random MAC, HT capability, and vendor IEs; `mwifiex_scan_channel_list()` splits large channel sets into multiple firmware scan commands and chooses legacy vs extended scan command IDs based on `adapter->ext_scan`.
- Response path: `mwifiex_ret_802_11_scan()` parses legacy scan command responses, TLVs, and BSS descriptors; `mwifiex_handle_event_ext_scan_report()` parses event-driven extended scan results; `mwifiex_parse_single_response_buf()` extracts per-BSS data and informs cfg80211 with `cfg80211_inform_bss()`.
- Security/compatibility logic: `mwifiex_is_network_compatible()` and helpers evaluate WEP/WPA/WPA2/WAPI/open/ad-hoc cases and disable 11n when TKIP-only security would make HT invalid.
- Background/hidden-SSID behavior: the file supports background scan config/query/stop, tracks hidden SSIDs seen on passive/radar channels, and triggers follow-up active scans via `mwifiex_active_scan_req_for_passive_chan()`.
- Dependencies: mwifiex command/firmware/core helpers, cfg80211/mac80211 structures and scan APIs, and 11h/channel utilities such as `mwifiex_11h_get_csa_closed_channel()`.
- Risks: extensive manual TLV/IE walking means malformed firmware or beacon data can trigger subtle bounds issues; scan state is shared across queues, work, and cfg80211 callbacks; beacon-buffer pointer rebasing in `mwifiex_save_curr_bcn()` must stay consistent with stored offsets.
- Study notes: trace the normal path as `mwifiex_request_scan()` -> `mwifiex_scan_networks()` -> `mwifiex_config_scan()` / `mwifiex_scan_channel_list()` -> `mwifiex_ret_802_11_scan()` or `mwifiex_handle_event_ext_scan_report()`; separately study `mwifiex_update_bss_desc_with_ie()` because many later compatibility decisions depend on fields populated there.
