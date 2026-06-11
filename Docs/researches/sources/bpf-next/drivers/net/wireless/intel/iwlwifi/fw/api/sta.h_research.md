# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/sta.h

Source group: `group-002806-3177545d8fc6`
Grouped report: `Docs/researches/groups/group-002806-3177545d8fc6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/sta.h`
- Purpose: station-table ABI for adding/modifying/removing peers, programming per-station security keys, WEP/IGTK material, BA setup hints, sleep/U-APSD behavior, and EOSP notifications.
- Important symbols/config: `enum iwl_sta_flags` packs TX power, aggregation size/density, width, and MIMO capability into one word; `struct iwl_mvm_add_sta_cmd_v7` and current `struct iwl_mvm_add_sta_cmd` are the core station commands; `enum iwl_sta_key_flag` plus `iwl_mvm_add_sta_key_*`, `iwl_mvm_mgmt_mcast_key_cmd*`, and `iwl_mvm_wep_key_cmd` define security payload formats; `IWL_ADD_STA_*` macros decode response status/BAID.
- Dependencies/integration: depends on standard kernel integer/endian types and MAC-related enums defined elsewhere (`iwl_ctxt_id_and_color`, station counts, queue APIs); sits at the boundary between mac80211 peer state and firmware station/link tables.
- Risks: command versions differ subtly but materially (`sleep_state_flags`/`station_type` layout, extra RX BA/U-APSD fields, `mac_id_n_color` reuse notes); `STA_KEY_FLG_WEP_13BYTES` and `STA_KEY_FLG_KEY_32BYTES` share a bit with type-dependent meaning; `tfd_queue_msk` is documented obsolete for newer TX APIs, so callers must gate usage by firmware generation.
- Study notes: read add-sta in three passes: identity/context, station capability flags, then BA/sleep/U-APSD modifiers; for keys, keep v1 TKIP-specific format separate from v2/v3 common format; response handling matters because BA session setup piggybacks on station add/modify.
