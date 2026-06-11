# Research: sources/bpf-next/net/mac80211/wme.h

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac80211/wme.h`
- Purpose: exposes queue selection and QoS-header helpers for the rest of mac80211.
- Important symbols: `ieee80211_select_queue_80211()`, `ieee80211_select_queue()`, `ieee80211_set_qos_hdr()`.
- Dependencies: `ieee80211_i.h`, skb/netdevice definitions.
- Integration role: narrow interface for TX classification logic; implementation details remain in `wme.c`.
- Risks: none in the header itself beyond the implicit contract that callers pass fully formed 802.11 headers to `_80211()` and Ethernet frames to the generic selector.
- Study notes: useful for locating where TX AC/TID assignment enters the stack.
