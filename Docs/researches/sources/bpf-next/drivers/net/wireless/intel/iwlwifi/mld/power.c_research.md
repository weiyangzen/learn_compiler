# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/power.c

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/power.c`
- Purpose: builds and sends device-level and MAC-level power-management commands, beacon-filter configuration, AP TX-power constraints, and per-link TX-power reductions.
- Device/MAC power flow: `iwl_mld_update_device_power()` derives global power-save enablement from module param `iwlmld_mod_params.power_scheme` and per-STA `ps_disabled`; `iwl_mld_update_mac_power()` builds `iwl_mac_power_cmd` through `iwl_mld_power_build_cmd()`.
- Important configuration: DTIM skipping (`iwl_mld_power_config_skip_dtim()`), keepalive minimum (`POWER_KEEP_ALIVE_PERIOD_SEC`), low-latency/P2P shorter timeouts, wowlan timeouts, and optional SMPS/LPRX/UAPSD flags based on firmware version and link parameters.
- UAPSD logic: `iwl_mld_power_configure_uapsd()` sets advanced PM, misbehaving-AP handling, QoS-no-data poll TID, snooze interval/window, or pure PS-Poll mode from queue params and debugfs override.
- Regulatory/power integration: `iwl_mld_send_ap_tx_power_constraint_cmd()` sends 6 GHz AP-type/TPE-derived constraints; `iwl_mld_set_tx_power()` sends `REDUCE_TX_POWER_CMD` in v10/v11 layout depending on firmware version.
- Risks/study notes: for MLD VIFs, the firmware consumes one VIF-wide power config, so the code picks the lowest active link’s config. That simplification may matter when active links have divergent beacon/DTIM parameters.
