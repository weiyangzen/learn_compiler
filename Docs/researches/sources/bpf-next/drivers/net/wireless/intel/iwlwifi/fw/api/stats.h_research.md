# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/stats.h

Source group: `group-002806-3177545d8fc6`
Grouped report: `Docs/researches/groups/group-002806-3177545d8fc6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/stats.h`
- Purpose: firmware statistics ABI, spanning legacy monolithic stats notifications/commands and newer typed system-statistics notifications for operational/PHY/MAC/RX/TX/HE telemetry.
- Important symbols/config: legacy path uses `iwl_statistics_cmd`, `iwl_notif_statistics_v10/v11/current`, and the `mvm_statistics_*` family; newer path uses `iwl_system_statistics_cmd`, `iwl_statistics_ntfy_hdr`, `enum iwl_fw_statistics_type`, and typed notifications like `iwl_statistics_operational_ntfy`, `iwl_statistics_phy_ntfy`, `iwl_statistics_tx_ntfy`, and `iwl_statistics_he_ntfy`.
- Dependencies/integration: explicitly includes [`mac.h`] and [`mac-cfg.h`] for constants such as `NUM_MAC_INDEX`, `MAC_INDEX_AUX`, `IWL_FW_MAX_LINKS`, and station counts; consumed by diagnostics, telemetry export, beacon/radio health tracking, and coexistence/performance analysis.
- Risks: this file mixes multiple incompatible generations of the same conceptual counters; many arrays are sized by external macros, so host code must compile against matching header versions; some field descriptions remain vague or firmware-centric, making semantic misuse easy even when the layout is correct.
- Study notes: first distinguish “legacy statistics notification” from “system statistics command/typed notifications”; then track per-MAC, per-link, per-PHY, and per-STA scopes separately; version comments matter because field additions like `radio_voltage`, `load_stats`, and changed MAC-count arrays alter the wire size.
