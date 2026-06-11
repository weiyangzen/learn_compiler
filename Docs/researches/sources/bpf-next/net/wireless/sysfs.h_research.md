# Research: sources/bpf-next/net/wireless/sysfs.h

Source group: `group-004156-e15b43faea1e`
Grouped report: `Docs/researches/groups/group-004156-e15b43faea1e_research.md`

## `sources/bpf-next/net/wireless/sysfs.h`
- Purpose: small header exposing sysfs-class lifecycle for wireless core.
- Important symbols/config: `wiphy_sysfs_init()`, `wiphy_sysfs_exit()`, and `extern struct class ieee80211_class`.
- Dependencies/integration: consumed by cfg80211 core initialization/shutdown code; no logic here.
- Risks/study notes: ABI surface is minimal, but `ieee80211_class` is global shared state, so initialization order matters outside this snippet.
