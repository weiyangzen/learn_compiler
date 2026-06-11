# Research: sources/bpf-next/net/mac80211/chan.c

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/chan.c`
- Purpose: core mac80211 channel-context manager for creating, sharing, reserving, replacing, assigning, and freeing `ieee80211_chanctx` objects across interfaces, links, and NAN schedule channels.
- Important symbols/configuration: `ieee80211_chanctx_user_iter` plus `for_each_chanctx_user_*` macros drive all user enumeration; `ieee80211_chanreq_*` helpers define equality/compatibility; `replace_state`, `will_be_used`, `reserved_chanctx`, `reserved_ready`, `driver_present`, `radar_required`, and `conf.min_def` are the key state fields.
- Dependencies: heavily coupled to cfg80211 chandef helpers, `ieee80211_local` lists (`interfaces`, `chanctx_list`, `sta_list`), RCU/wiphy locking, driver callbacks in `driver-ops.h`, and rate-control updates via `rate_control_rate_update()`.
- Integration role: this is the state machine behind normal channel use (`_ieee80211_link_use_channel()`), reservation-based channel switch / CSA flows, in-place context replacement, SMPS/radar/min-width recalculation, AP-VLAN chanctx propagation, and exported chanctx iteration APIs.
- Risks: the reservation/replacement flow is stateful and fragile, especially around `replace_state` transitions, `assign_on_failure` / `in_reconfig` paths that may keep going after driver errors, and the mixed RCU + mutex assumptions; bandwidth change notifications are deliberately sequenced before/after driver ops, so reordering would likely break station bandwidth tracking.
