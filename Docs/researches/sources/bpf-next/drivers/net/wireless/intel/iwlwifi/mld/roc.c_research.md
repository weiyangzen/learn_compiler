# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/roc.c

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/roc.c`
- Purpose: implements remain-on-channel lifecycle for P2P-device and station/hotspot use, with auxiliary station management and EMLSR blocking/unblocking around ROC activity.
- Important flow: `iwl_mld_start_roc()` maps mac80211 ROC type to firmware `enum iwl_roc_activity`, ensures only one ROC per activity type, blocks EMLSR on all relevant VIFs, creates an aux STA, fills `iwl_roc_req`, and sends `ROC_CMD`.
- Teardown: `iwl_mld_cancel_roc()` sends a remove command, cancels queued async notifications for the ROC object, and calls `iwl_mld_destroy_roc()`; destruction resets `roc_activity`, unblocks EMLSR, waits with `synchronize_net()`, flushes aux-sta TXQs, and removes the aux STA.
- Notification role: `iwl_mld_handle_roc_notif()` finds the owning VIF by activity, tolerates races with cancellation, calls `ieee80211_ready_on_channel()` on successful start, and otherwise expires or destroys ROC then notifies mac80211.
- Dependencies: cfg80211/mac80211 ROC APIs, aux STA helpers, notification cancellation infrastructure, and EMLSR policy from `mlo.c`.
- Risks/study notes: start path blocks EMLSR across active interfaces before aux-sta allocation; some error paths return without obvious immediate unblock in this file, so surrounding caller expectations matter.
