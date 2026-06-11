# Research: sources/bpf-next/net/mac80211/nan.c

Source group: `group-004093-6bba90a23d0b`
Grouped report: `Docs/researches/groups/group-004093-6bba90a23d0b_research.md`

## `sources/bpf-next/net/mac80211/nan.c`
- Purpose: implements mac80211 NAN scheduling on both local and peer sides: local schedule installation, deferred schedule completion, peer schedule storage, channel-context binding, and NDI carrier state updates.
- Important symbols:
  - `ieee80211_nan_set_local_sched()` is the main state transition function. It validates limits, backs up current schedule, removes obsolete channels, reuses or allocates new channel contexts, installs the slot map, and rolls back on failure.
  - `ieee80211_nan_sched_update_done()` finalizes a deferred update, clears `sched_cfg->deferred`, removes channels previously marked in `sdata->u.nan.removed_channels`, recalculates SMPS, and notifies cfg80211.
  - `ieee80211_nan_set_peer_sched()` allocates a variable-sized `ieee80211_nan_peer_sched`, maps peer channels onto compatible local channel contexts, swaps it into `sta->sta.nan_sched`, calls the driver, and reverts on failure.
  - `ieee80211_nan_update_ndi_carrier()` and `ieee80211_nan_has_common_slots()` decide whether a NAN data interface has at least one common slot/channel with any authorized peer and toggle `netif_carrier_*`.
- Dependencies/configuration:
  - Heavy use of cfg80211 NAN structures and limits such as `IEEE80211_NAN_MAX_CHANNELS`, `CFG80211_NAN_MAX_PEER_MAPS`, `CFG80211_NAN_SCHED_NUM_TIME_SLOTS`.
  - Depends on channel-context helpers (`ieee80211_find_or_create_chanctx()`, `ieee80211_recalc_*chanctx()`), `sta_info`, and driver callbacks `drv_vif_cfg_changed()` / `drv_nan_peer_sched_changed()`.
  - Assumes wiphy lock held for most mutating paths via `lockdep_assert_wiphy()`.
- Integration role: sits between cfg80211/NL80211 NAN schedule requests and driver/mac80211 channel-context state; it also links schedule changes to NDI carrier visibility.
- Risks:
  - Rollback logic in `ieee80211_nan_set_local_sched()` is intricate; stale `chanctx_conf` or mismatched deferred/non-deferred paths would be easy regression points.
  - Peer map maintenance updates raw pointers into compacted `peer_sched->channels[]`; any future layout change must preserve pointer-fixup logic.
  - Several `WARN_ON()` branches treat impossible states as recoverable; bad validation upstream could leave partially applied state.
- Study notes:
  - Read local schedule flow first, then deferred completion, then peer schedule mapping.
  - The key invariant is that peer channels do not own chanctxs; they alias compatible local `chanctx_conf`.
