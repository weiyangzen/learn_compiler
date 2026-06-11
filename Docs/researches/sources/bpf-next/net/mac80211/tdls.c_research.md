# Research: sources/bpf-next/net/mac80211/tdls.c

Source group: `group-004095-e6e40f6cebb1`
Grouped report: `Docs/researches/groups/group-004095-e6e40f6cebb1_research.md`

## `sources/bpf-next/net/mac80211/tdls.c`
- Purpose: implements TDLS management frame construction, setup/teardown orchestration, capability/IE composition, link enable/disable operations, and TDLS channel-switch request/response handling.
- Important symbols/configuration: `ieee80211_tdls_add_*()` helpers build TDLS IEs (extended capabilities, supported channels, operating classes, WMM params, link ID, HT/VHT/HE/EHT capability blocks); `ieee80211_tdls_build_mgmt_packet_data()` allocates and populates management/data-encapsulated TDLS packets; `ieee80211_tdls_mgmt_setup()` and `_teardown()` impose queue/peer-state sequencing; `ieee80211_tdls_oper()` toggles authorized direct-link use; channel switching is driven by `ieee80211_tdls_channel_switch()`, `ieee80211_process_tdls_channel_switch_*()`, and template builders.
- Dependencies/integration: relies on managed-station `sdata->u.mgd` state, STA objects from `sta_info`, driver ops for discovery protection and TDLS channel switching, rate control updates on bandwidth changes, and cfg80211/wiphy regulatory helpers for allowed off-channel operation.
- Risks: setup/teardown sequencing is delicate because traffic must be forced through the AP until direct peer auth is complete, and teardown may need resend-via-AP fallback if direct ACK fails. Channel-switch parsing validates operating class/channel/IEs manually and can reject malformed or unsupported requests. TDLS state is split across user-triggered nl80211 operations, per-peer STA flags, delayed work, and pending skb tracking.
- Study notes: treat the file as two subsystems: management frame synthesis and operational state transitions. The IE builders are valuable for understanding what capabilities TDLS exposes; the `ieee80211_tdls_oper()` path shows how authorization and queue draining are coordinated with STA removal.
