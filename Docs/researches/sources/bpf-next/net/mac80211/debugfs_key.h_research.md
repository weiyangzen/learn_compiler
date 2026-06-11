# Research: sources/bpf-next/net/mac80211/debugfs_key.h

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/debugfs_key.h`
- Purpose: public declarations/stubs for key-related debugfs helpers.
- Important symbols/configuration: add/remove/update-default helpers are real only with `CONFIG_MAC80211_DEBUGFS`; otherwise all compile to empty inlines.
- Dependencies: relies on forward-visible `ieee80211_key` / `ieee80211_sub_if_data` types.
- Integration role: used from key-management code without local `#ifdef` clutter.
- Study notes: the API covers both lifecycle and symlink maintenance for default unicast/multicast/mgmt/beacon keys.
