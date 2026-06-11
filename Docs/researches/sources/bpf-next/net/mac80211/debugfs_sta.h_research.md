# Research: sources/bpf-next/net/mac80211/debugfs_sta.h

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/debugfs_sta.h`
- Purpose: declarations/stubs for station and link-station debugfs helpers.
- Important symbols/configuration: add/remove helpers for both station scopes, plus driver-subtree add/remove, are compiled out when `CONFIG_MAC80211_DEBUGFS` is disabled.
- Dependencies: includes `sta_info.h`.
- Integration role: used by STA lifecycle code and driver wrapper code.
- Study notes: the split between STA-level and link-STA-level APIs mirrors mac80211’s MLO structure.
