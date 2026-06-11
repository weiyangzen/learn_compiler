# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tt.c

Source group: `group-002820-34dfcf73dfb2`
Grouped report: `Docs/researches/groups/group-002820-34dfcf73dfb2_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tt.c`
- Purpose: thermal throttling and cTDP management, including CT Kill entry/exit, dynamic SMPS, TX protection/backoff, and Linux thermal framework integration.
- Important symbols: `iwl_mvm_enter_ctkill()` / `iwl_mvm_exit_ctkill()` gate hard thermal shutdown; `iwl_mvm_get_temp()` abstracts temperature retrieval across firmware versions; `iwl_mvm_tt_handler()` applies policy thresholds; `iwl_mvm_ctdp_command()` sends `CTDP_CONFIG_CMD`; `iwl_mvm_send_temp_report_ths_cmd()` exports trip thresholds to firmware; `iwl_mvm_thermal_initialize()` / `iwl_mvm_thermal_exit()` manage subsystem lifetime.
- Dependencies: firmware temperature notifications and commands, transport/RF-ID info for budget selection, station iteration for per-station TX protection, SMPS update hooks, and optional `CONFIG_THERMAL` interfaces for thermal zone/cooling device registration.
- Integration role: this is the driver’s thermal policy layer. It can directly influence station behavior (`iwl_mvm_tx_protection()`), rate/SMPS behavior, TX backoff, and cTDP power budgeting.
- Risks: behavior differs sharply depending on “thermal throttling in FW” support and firmware command version. CT Kill exit for non-FW TT temporarily restarts enough driver state to read temperature, so recovery sequencing is delicate.
- Study notes: split the file mentally into four parts: notification parsing, policy engine (`iwl_mvm_tt_handler()`), temperature command plumbing, and `CONFIG_THERMAL` registration helpers. The default thermal thresholds are embedded here and are part of observable runtime policy.
