# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/btcoex.c

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/btcoex.c`
- Purpose: Bluetooth coexistence policy focused on DHCP windows, especially when SCO/eSCO traffic is active.
- Important symbols: `struct brcmf_btcoex_info` state machine storage; firmware register access via `brcmf_btcoex_params_read/write()`; `brcmf_btcoex_boost_wifi()` saves/restores BTC registers; `brcmf_btcoex_handler()` drives the timed DHCP opportunity/boost sequence; `brcmf_btcoex_set_mode()` is the public entry point.
- Dependencies/integration: uses cfg80211 vif context, firmware iovar access (`btc_params`), Linux timers/workqueues, and critical-protocol notifications (`cfg80211_crit_proto_stopped`).
- Risks: register save/restore is split into two phases with state flags; misordered start/end calls can leave coexistence parameters overridden; SCO detection is heuristic sampling of firmware parameter 27.
- Study notes: model it as a small timed state machine, not as generic BT coexistence support; the logic is specifically biased around DHCP latency.
