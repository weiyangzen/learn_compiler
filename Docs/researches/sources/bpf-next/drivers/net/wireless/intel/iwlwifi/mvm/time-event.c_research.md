# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-event.c

Source group: `group-002820-34dfcf73dfb2`
Grouped report: `Docs/researches/groups/group-002820-34dfcf73dfb2_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-event.c`
- Purpose: firmware time-event/session-protection/remain-on-channel engine for MVM, including CSA handling and ROC cleanup.
- Important symbols: `iwl_mvm_te_clear_data()` resets TE bookkeeping; `iwl_mvm_time_event_send_add()` is the common add path; `iwl_mvm_protect_session()` and `iwl_mvm_schedule_session_protection()` keep the device present for association; `iwl_mvm_start_p2p_roc()` / `iwl_mvm_stop_roc()` manage ROC; `iwl_mvm_schedule_csa_period()` handles channel-switch absence windows; RX handlers (`iwl_mvm_rx_time_event_notif()`, `iwl_mvm_rx_roc_notif()`, `iwl_mvm_rx_session_protect_notif()`) reconcile FW notifications.
- Dependencies: broad coupling to vif state, station/queue cleanup (`iwl_mvm_flush_sta`, bcast/aux station removal), firmware notification wait framework, command-version checks for `ROC_CMD` and `SESSION_PROTECTION_CMD`, and mac80211 ROC/CSA callbacks.
- Integration role: this file is the scheduler-facing control plane that other features lean on: association protection, P2P ROC, HS2.0 aux ROC, CSA absence, and TDLS protection all pass through it.
- Risks: notification ordering matters a lot; the code explicitly works around races where start/end notifications can arrive around command responses or explicit removals. `te_data->id` is reused for different meanings under session protection, which is compact but easy to misuse.
- Study notes: separate three mechanisms when reading: classic `TIME_EVENT_CMD`, newer `SESSION_PROTECTION_CMD`, and `ROC_CMD`/hotspot ROC. Cleanup paths intentionally converge in `iwl_mvm_cleanup_roc()` and `__iwl_mvm_remove_time_event()`.
