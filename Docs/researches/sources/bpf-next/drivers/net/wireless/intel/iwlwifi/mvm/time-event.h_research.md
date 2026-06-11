# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-event.h

Source group: `group-002820-34dfcf73dfb2`
Grouped report: `Docs/researches/groups/group-002820-34dfcf73dfb2_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-event.h`
- Purpose: declarations and high-level contract for time events, session protection, ROC, and CSA period scheduling.
- Important symbols/configuration: public helpers `iwl_mvm_protect_session()`, `iwl_mvm_stop_session_protection()`, `iwl_mvm_start_p2p_roc()`, `iwl_mvm_stop_roc()`, `iwl_mvm_schedule_csa_period()`, `iwl_mvm_schedule_session_protection()`; constants `IWL_MVM_TE_SESSION_PROTECTION_MAX_TIME_MS` and `_MIN_TIME_MS`; inline `iwl_mvm_te_scheduled()`.
- Dependencies: includes `fw-api.h` and `mvm.h`; comments document the firmware add/response/start notification flow.
- Integration role: shared interface consumed by TDLS, association/channel-switch flows, and ROC callers.
- Risks: the API abstracts multiple firmware mechanisms behind similar names, so call-site intent matters. Header comments are important to avoid confusing “scheduled”, “running”, and “started”.
- Study notes: the doc comments explain the conceptual model better than the implementation: send command, capture UID, then wait for start notification if needed.
