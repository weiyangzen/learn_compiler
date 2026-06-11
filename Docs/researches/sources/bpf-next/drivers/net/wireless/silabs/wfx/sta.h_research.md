# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/sta.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/sta.h`
- Purpose: declarations for mac80211 callbacks plus a small per-station private structure.
- Important symbols: `struct wfx_sta_priv { link_id, vif_id; }` and prototypes for start/stop/config/filter/AP/scan/PM/channel-context helpers and firmware-event callbacks.
- Integration/risk/study notes: this header is the public surface of the policy/mac80211 layer. It is a good checklist for all driver behaviors implemented in `sta.c`.
