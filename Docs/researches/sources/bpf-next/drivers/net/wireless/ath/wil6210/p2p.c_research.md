# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/p2p.c

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/p2p.c`
- Implements P2P social-channel search and remain-on-channel listen behavior over WMI, with timer/work-based expiration and deferred listen when a scan is already in flight.
- Important symbols: `wil_p2p_search()`, `wil_p2p_listen()`, `wil_p2p_cancel_listen()`, `wil_p2p_stop_discovery()`, `wil_p2p_start_listen()`, and the work handlers for expiration and delayed listen.
- Depends on WMI P2P commands (`wmi_p2p_cfg`, `wmi_start_search`, `wmi_start_listen`, `wmi_stop_discovery`, `wmi_set_ie`, `wmi_set_ssid`), cfg80211 callbacks, `vif->scan_request`, and `wil->radio_wdev`.
- Integration role is the cfg80211 off-channel/P2P control layer for the driver’s main VIF.
- Risks: there are two states for discovery, “pending due to active scan” and “actually started”, both carried in `p2p->discovery_started` plus `pending_listen_wdev`; failure paths must emit the right cfg80211 completion event or userspace will hang.
- Study notes: social scan detection is narrow by design: exactly one channel and HW value `2`.
