# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_event.c

Source group: `group-002830-b0bacd413b73`
Grouped report: `Docs/researches/groups/group-002830-b0bacd413b73_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_event.c`
- **Purpose:** Handles asynchronous firmware events for station-side runtime state: disconnects, power-save transitions, scan notifications, IBSS/TDLS changes, TX pause, multi-channel status, coexistence tuning, and firmware dump events.
- **Important symbols/configuration:** `mwifiex_process_sta_event()` is the main switch; `mwifiex_reset_connect_state()` is the core disconnect/reset routine; helpers handle IBSS peer capability parsing, TDLS event parsing, STA/UAP TX-pause TLVs, multi-channel info, BT coexistence TLVs, and USB firmware dump accumulation.
- **Dependencies:** Consumes `adapter->event_cause`, `event_body`, and `event_skb` populated by the bus layer; updates cfg80211 via disconnect/CQM/MIC/ROC notifications; interacts with TDLS, WMM, 11n/11h, host-MLME, and device-dump helpers defined elsewhere.
- **Integration role:** This is the async control-plane counterpart to `sta_cmdresp.c`. Command responses reflect solicited firmware replies; this file handles unsolicited state changes and translates them into driver/cfg80211 state transitions. It also triggers follow-up commands such as WMM status query, IBSS coalescing query, ADDBA response, and host-sleep activation.
- **Risks:** Large switch with many side effects on shared state (`media_connected`, `port_open`, `ps_state`, TDLS status, queues). Several event parsers depend on exact event-body layouts and lengths; `mwifiex_check_ibss_peer_capabilities()` in particular has dense pointer arithmetic worth re-verifying before modification. USB firmware-dump accumulation must avoid overflow and partial-transfer corner cases.
- **Study notes:** Start with `mwifiex_reset_connect_state()` because many events funnel into it. Then trace power-save events (`EVENT_PS_SLEEP`, `EVENT_PS_AWAKE`, `EVENT_DEEP_SLEEP_AWAKE`) and transport-adjacent events (`EVENT_TX_DATA_PAUSE`, `EVENT_MULTI_CHAN_INFO`, `EVENT_FW_DUMP_INFO`) to see how async firmware state feeds back into both network and bus behavior.
