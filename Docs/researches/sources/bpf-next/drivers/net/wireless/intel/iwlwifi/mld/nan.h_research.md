# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/nan.h

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/nan.h`
- Purpose: declaration surface for NAN support, lifecycle, notification handlers, and cancellation hooks.
- Integration role: lets the central notification layer register NAN handlers and lets mac80211 op callbacks drive start/change/stop.
- Important API split: start/change/stop use `ieee80211_hw` + `ieee80211_vif`; notification callbacks use raw `iwl_rx_packet`; cancel callbacks participate in async notification-object cleanup.
- Study notes: minimal header, but the existence of explicit cancel hooks shows NAN notifications are treated as persistent async work items rather than only immediate callbacks.
