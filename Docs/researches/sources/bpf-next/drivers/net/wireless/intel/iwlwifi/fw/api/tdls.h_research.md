# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/tdls.h

Source group: `group-002806-3177545d8fc6`
Grouped report: `Docs/researches/groups/group-002806-3177545d8fc6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/tdls.h`
- Purpose: TDLS control ABI for peer channel switch, off-channel timing, PTI/template configuration, and firmware-maintained TDLS sequencing state.
- Important symbols/config: `enum iwl_tdls_channel_switch_type`, `struct iwl_tdls_channel_switch_cmd` and nested timing/frame structs, `struct iwl_tdls_config_cmd`, per-peer `iwl_tdls_sta_info`, and response structs returning last-used sequence numbers.
- Dependencies/integration: includes [`fw/api/tx.h`] for embedded `iwl_tx_cmd_v6_params` and [`fw/api/phy-ctxt.h`] for `iwl_fw_channel_info`; integrated with TDLS peer management and firmware-based transmission of TDLS management/PTI frames.
- Risks: flexible template payloads plus explicit offsets (`switch_time_offset`, `pti_req_data_offset`) make bounds/size handling critical; `IWL_TDLS_STA_COUNT` hard-caps peer bookkeeping; command comments imply driver/FW split responsibility for sequence numbers and initiator role, so stale host state can desynchronize off-channel flows.
- Study notes: treat the channel-switch command as “policy + timing + frame template”; the config command is the long-lived state carrier, while the channel-switch command is the per-operation trigger; note that all visible TX embedding uses the older v6 TX command format.
