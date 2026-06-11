# Research: sources/bpf-next/net/wireless/ap.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/ap.c`
- Purpose: AP/GO shutdown helper implementation.
- Important symbols: internal `___cfg80211_stop_ap()` does per-link checks and cleanup; public `cfg80211_stop_ap()` either targets one link or iterates `for_each_valid_link`.
- Dependencies: driver op `rdev->ops->stop_ap`, nl80211 notification `nl80211_send_ap_stopped()`, QoS map reset, DFS update scheduling, and disconnect work scheduling.
- Integration role: normalizes AP teardown state in `wireless_dev`, clears beacon/chandef/SSID state, and notifies userspace after successful driver stop.
- Risks: multi-link behavior preserves the last nonzero error when stopping all links, so partial failure is possible. State reset happens only on successful driver return.
- Study notes: link-aware AP state lives in `wdev->links[link_id].ap`, while SSID remains in `wdev->u.ap`.
