# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/phy.h

Source group: `group-002805-13f50682cd15`
Grouped report: `Docs/researches/groups/group-002805-13f50682cd15_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/phy.h`
Thermal/PHY operations header centered on DTS temperature sensing, CT-kill, cTDP, temp thresholds, and a few PHY control commands.

- Purpose: enumerates PHY-group subcommands and packed command/notification structs for DTS measurements, cTDP budgeting, CT-kill notifications, temperature threshold reporting, antenna gain/SAR/table commands, and 6 GHz AP TX power constraints.
- Important symbols: `iwl_phy_ops_subcmd_ids`, DTS request/notification structs (`iwl_dts_measurement_cmd`, `iwl_ext_dts_measurement_cmd`, `iwl_dts_measurement_notif*`, `iwl_dts_measurement_resp`), `ct_kill_notif`, `iwl_ctdp_cmd`, `temp_report_ths_cmd`.
- Configuration model: small enums define measurement flags, DTS mode/sensor/bit mode, cTDP operations. Threshold arrays are fixed at `IWL_MAX_DTS_TRIPS`.
- Dependencies: includes `<linux/types.h>` and `<linux/bits.h>` only. Some subcommands named in comments point to structs defined in `power.h`, so this file is part of a broader PHY/power ABI set.
- Integration role: used by thermal and platform-power management paths to query temperature/voltage, react to CT-kill, and set temperature trip points. It is lower-level than link/MAC configuration.
- Risks/study notes: comments mention unioned command choices and external structs not defined locally, so consumers must know the subcommand-to-struct mapping from surrounding code. `ct_kill_notif` intentionally covers two versions in one layout; only v2 uses `dts` and `scheme`.
