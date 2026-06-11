# Research: sources/bpf-next/net/mac80211/sta_info.h

Source group: `group-004095-e6e40f6cebb1`
Grouped report: `Docs/researches/groups/group-004095-e6e40f6cebb1_research.md`

## `sources/bpf-next/net/mac80211/sta_info.h`
- Purpose: declares the station/link data model, flag space, aggregation structs, fast-tx/rx cache structs, fragment cache, stats encoding helpers, and public APIs used by the rest of mac80211.
- Important symbols/configuration: `enum ieee80211_sta_info_flags` is the central flag namespace; `struct sta_info` is the master per-peer object and embeds `struct ieee80211_sta` last for driver ABI layout; `struct link_sta_info` holds per-link MLO state/stats; `struct sta_ampdu_mlme`, `tid_ampdu_tx`, and `tid_ampdu_rx` define BA session state; `STA_MAX_TX_BUFFER`, `STA_TX_BUFFER_EXPIRE`, and `STA_INFO_CLEANUP_INTERVAL` tune AP powersave buffering; `sta_stats_encode_rate()` and `STA_STATS_FIELD_*` pack RX rate information into a compact `u32`.
- Dependencies/integration: includes kernel list/workqueue/rhashtable/u64-stats machinery plus `key.h`; exported inline helpers (`set_sta_flag`, `test_sta_flag`, `for_each_sta_info`, `for_each_link_sta_info`) encode the expected concurrency model for all users.
- Risks: `struct sta_info` layout is sensitive because embedded/public fields are shared with drivers and fast paths. Comments explicitly mark which fields are RX-only, TX-only, RCU-managed, or lock-protected; violating those rules would create data races. The flag helpers forbid direct use of `AUTH`/`ASSOC`/`AUTHORIZED` through generic setters because those are tied to state machine transitions.
- Study notes: this header is the map for understanding `sta_info.c`. Pay attention to comments around lifetime and locking of A-MPDU structs, the MLO `deflink`/`link[]` model, and the distinction between public `ieee80211_sta` state and internal `sta_info` bookkeeping.
