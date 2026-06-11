# Research: sources/bpf-next/net/mac80211/ht.c

Source group: `group-004090-8b95087357ad`
Grouped report: `Docs/researches/groups/group-004090-8b95087357ad_research.md`

## `sources/bpf-next/net/mac80211/ht.c`
Purpose: handles 802.11n/HT capability negotiation, HT override application, BA session lifecycle, SMPS action transmission, and channel-width notifications.

Important symbols/configuration:
- `ieee80211_apply_htcap_overrides()` applies per-interface user-configured overrides from `sdata->u.mgd` or `sdata->u.ibss`.
- `ieee80211_ht_cap_ie_to_sta_ht_cap()` merges peer HT IE with local capabilities into `link_sta->pub->ht_cap`, `bandwidth`, `cur_max_bandwidth`, `smps_mode`, and `agg.max_amsdu_len`.
- BA/session control:
  - `ieee80211_sta_tear_down_BA_sessions()`
  - `ieee80211_ba_session_work()`
  - `ieee80211_send_delba()`
  - `ieee80211_process_delba()`
- SMPS control:
  - `ieee80211_smps_mode_to_smps_mode()`
  - `ieee80211_send_smps_action()`
  - `ieee80211_request_smps()`
- `ieee80211_ht_handle_chanwidth_notif()` updates peer bandwidth and notifies cfg80211/rate control after HT operating mode changes.

Dependencies:
- `ieee80211_i.h` for interface/link/station data and helper prototypes.
- `rate.h` and rate control callbacks.
- Many low-level BA helpers (`__ieee80211_*_ba_session`, `ieee80211_assign_tid_tx`, `ieee80211_tx_ba_session_handle_start`) are external.

Integration role:
- HT IE parsing feeds station capability state used by rate control and later VHT/HE bandwidth logic.
- BA worker bridges driver/offload events, software timers, TXQ fragment state, and callback sequencing.
- SMPS requests are queued as `wiphy_work` against managed links.

Risks:
- `ieee80211_ht_cap_ie_to_sta_ht_cap()` uses current link channel width to bound effective RX bandwidth; wrong `link_conf` state would distort negotiated bandwidth.
- BA session worker has delicate locking/order: `sta->lock`, `fq->lock`, `synchronize_net()`, and requeueing when fragments are in flight.
- In `ieee80211_sta_tear_down_BA_sessions()`, cleanup behavior differs for `AGG_STOP_DESTROY_STA`; this path assumes pending stop callbacks may still need manual completion.

Study notes:
- Override handling is asymmetric: some fields only allow disabling, some enabling, and AMPDU tuning allows reducing factor or increasing density.
- `ieee80211_send_smps_action()` encodes both `link_id` and `smps` into `info->status_data`, indicating later TX status processing depends on that packed format.
