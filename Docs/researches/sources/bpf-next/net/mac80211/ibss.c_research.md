# Research: sources/bpf-next/net/mac80211/ibss.c

Source group: `group-004090-8b95087357ad`
Grouped report: `Docs/researches/groups/group-004090-8b95087357ad_research.md`

## `sources/bpf-next/net/mac80211/ibss.c`
Purpose: full IBSS/ad-hoc mode implementation: join/create/merge/disconnect logic, beacon/probe-response generation, peer STA tracking, CSA handling, and management-frame processing.

Important symbols/configuration:
- Timing/constants:
  - `IEEE80211_SCAN_INTERVAL`
  - `IEEE80211_IBSS_JOIN_TIMEOUT`
  - `IEEE80211_IBSS_MERGE_INTERVAL`
  - inactivity limits and `IEEE80211_IBSS_MAX_STA_ENTRIES`
- Beacon/probe response generation:
  - `ieee80211_ibss_build_presp()`
  - `ieee80211_ibss_csa_beacon()`
- Join/create/disconnect flow:
  - `__ieee80211_sta_join_ibss()`
  - `ieee80211_sta_join_ibss()`
  - `ieee80211_sta_create_ibss()`
  - `ieee80211_ibss_disconnect()`
  - `ieee80211_ibss_join()` / `ieee80211_ibss_leave()`
- Peer handling:
  - `ieee80211_ibss_add_sta()`
  - `ieee80211_ibss_finish_sta()`
  - `ieee80211_ibss_rx_no_sta()`
  - `ieee80211_ibss_sta_expire()`
- State machine/work:
  - `ieee80211_ibss_work()`
  - `ieee80211_sta_find_ibss()`
  - `ieee80211_sta_merge_ibss()`
  - timer/work setup helpers
- CSA processing:
  - `ieee80211_ibss_process_chanswitch()`
  - `ieee80211_ibss_finish_csa()`
  - `ieee80211_csa_connection_drop_work()`

Dependencies:
- Heavy use of cfg80211/mac80211 helpers for channel legality, DFS, scan requests, BSS database, beacon IE builders, HT/VHT parsing, and rate control.
- State definitions from `ieee80211_i.h`, especially `struct ieee80211_if_ibss`.
- Driver hooks `drv_join_ibss()`, `drv_leave_ibss()`, `drv_reset_tsf()`, `drv_tx_last_beacon()`.

Integration role:
- Owns the ad-hoc MLME state machine (`SEARCH` vs `JOINED`) and drives scans, channel acquisition, beacon enablement, and cfg80211 notifications.
- Builds outgoing IBSS beacon/probe-response templates including optional HT/VHT IEs and WMM info.
- Tracks peers through `sta_info`, including incomplete station staging for frames received before full insertion.

Risks:
- Several paths mutate shared state under wiphy/RCU/spinlock discipline; correctness depends on lock ordering and `synchronize_net()` / `synchronize_rcu()` barriers.
- `ieee80211_ibss_finish_csa()` directly rewrites `cbss->channel` with a comment noting this is questionable cfg80211 data mutation.
- `ieee80211_ibss_join()` duplicates `params->ie` into `sdata->u.ibss.ie` without freeing any previous buffer here; correctness relies on join/leave lifecycle discipline.
- Channel-switch support intentionally disconnects on unsupported/incompatible announcements rather than partially adapting.

Study notes:
- Merge logic prefers the IBSS whose beacon TSF is ahead of the local TSF.
- `ieee80211_ibss_build_presp()` conditionally downgrades HT/VHT inclusion based on `chandef->width`, so width selection directly shapes transmitted capabilities.
- `ieee80211_update_sta_info()` is the key place where received beacon/probe data refreshes peer rates, WME, HT, VHT, and rate control state.
