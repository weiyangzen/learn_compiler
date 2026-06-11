# Research: sources/bpf-next/net/wireless/scan.c

Source group: `group-004156-e15b43faea1e`
Grouped report: `Docs/researches/groups/group-004156-e15b43faea1e_research.md`

## `sources/bpf-next/net/wireless/scan.c`
- Purpose: core `cfg80211` scan/BSS database implementation. It owns BSS lifetime, RB-tree/list indexing, scan completion flow, scheduled-scan bookkeeping, IE merging/defragmentation, hidden-SSID handling, MBSSID/MLD expansion, and 6 GHz colocated-scan construction.
- Important symbols/config: `bss_entries_limit` module param; `bss_ref_get()/bss_ref_put()` and `__cfg80211_unlink_bss()` for lifetime; `cfg80211_gen_new_ie()`, `cfg80211_merge_profile()`, `cfg80211_defragment_element()`, `cfg80211_defrag_mle()` for IE/profile synthesis; `cfg80211_scan()`, `cfg80211_scan_6ghz()`, `___cfg80211_scan_done()` for split-scan flow; `__cfg80211_bss_update()`/`cfg80211_inform_bss_data()` for ingesting driver-reported beacons/probe responses.
- Dependencies/integration: tightly coupled to `cfg80211_registered_device`, `nl80211` messaging, driver ops (`rdev_scan`, `rdev_inform_bss`, sched-scan ops), 802.11 IE parsers/helpers, RCU, workqueues, and optional WEXT compatibility. Several helpers are exported for normal kernel users or KUnit.
- Risks/study notes: this file is correctness-sensitive around mixed locking (`bss_lock` + RCU), refcount propagation through `hidden_beacon_bss`/`transmitted_bss`, malformed IE length handling, and rehash/unlink paths. The 6 GHz/MBSSID/MLD code is especially dense: follow data flow from `cfg80211_inform_bss_data()` and `cfg80211_scan_6ghz()` when studying feature behavior.
