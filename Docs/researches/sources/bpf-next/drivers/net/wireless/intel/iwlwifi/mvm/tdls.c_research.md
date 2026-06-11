# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tdls.c

Source group: `group-002820-34dfcf73dfb2`
Grouped report: `Docs/researches/groups/group-002820-34dfcf73dfb2_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tdls.c`
- Purpose: TDLS peer accounting and TDLS channel-switch control.
- Important symbols: `iwl_mvm_teardown_tdls_peers()` forces teardown requests; `iwl_mvm_tdls_sta_count()` and `iwl_mvm_recalc_tdls_state()` keep TDLS-related power/FW config in sync; `iwl_mvm_tdls_config()` sends `TDLS_CONFIG_CMD`; `iwl_mvm_tdls_config_channel_switch()` builds and sends `TDLS_CHANNEL_SWITCH_CMD`; `iwl_mvm_tdls_update_cs_state()` maintains the visible state machine.
- Dependencies: depends on `mvm->fw_id_to_mac_id[]` station lookup, TDLS state stored in `mvm->tdls_cs`, time-event/session-protection helpers from `time-event.*`, and mac80211 TDLS entry points/callbacks.
- Integration role: TDLS here is layered on top of station management and power/time-event support. It reuses station IDs, vif ownership, and delayed work to coordinate off-channel TDLS operation with the rest of channel scheduling.
- Risks: only one switching peer is supported at a time; the state machine rejects overlapping actions aggressively. The code depends on DTIM timing and delayed retries, so races around peer removal, stale responses, or channel-return timing are explicit concerns.
- Study notes: trace the state machine strings in `iwl_mvm_tdls_cs_state_str()` alongside `iwl_mvm_tdls_check_action()`. The main flow is request/response orchestration rather than peer creation; peer lifetime itself stays in station code.
