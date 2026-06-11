# Research: sources/bpf-next/net/mac80211/debugfs_netdev.h

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/debugfs_netdev.h`
- Purpose: declarations/stubs for interface/link debugfs lifecycle helpers.
- Important symbols/configuration: netdev add/remove/rename/recreate and per-link add/remove plus driver-subtree add/remove are all `CONFIG_MAC80211_DEBUGFS` gated.
- Dependencies: `ieee80211_i.h`.
- Integration role: central include for code that needs to rebuild debugfs trees when VIFs or links change.
- Study notes: the API distinguishes between core tree management and driver-owned subtree refresh.
