# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/uap_event.c

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/uap_event.c`
- Purpose: firmware event handling for AP mode.
- Important symbols/configuration: `mwifiex_check_uap_capabilities()` parses BSS-start TLVs to set `ap_11n_enabled`, `ap_11ac_enabled`, and WMM queue priorities; `mwifiex_process_uap_event()` handles STA assoc/deauth, BSS active/idle/start, BA/ADDBA/DELBA, TX status, power-save awake/sleep, scan/channel/radar events, and remain-on-channel expiry.
- Dependencies: cfg80211 station notifications, station-list management, 11n reorder/BA helpers, power-save helpers, tx-status parser, scan/11h/BT coexistence helpers.
- Integration role: AP-mode event demultiplexer from `adapter->event_cause/event_body/event_skb` into higher-level driver state changes and cfg80211 notifications.
- Risks: assoc-event parsing depends on firmware TLV layout in `event_body`; many cases mutate both cfg80211 state and internal station/BA state, so ordering matters. `EVENT_PS_AWAKE` has a dense nested path that conditionally sends a null packet and early-returns.
- Study notes: compare this with STA event handling elsewhere in the driver; this file shows the uAP-specific side effects most clearly.
