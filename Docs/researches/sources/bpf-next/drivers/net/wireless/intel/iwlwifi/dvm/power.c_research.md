# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/power.c

Source group: `group-002802-4dde6172ced6`
Grouped report: `Docs/researches/groups/group-002802-4dde6172ced6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/power.c`

Purpose: builds and applies firmware power-save commands for normal operation, thermal-throttle states, idle, WoWLAN, and forced CAM mode.

Important symbols/configuration:
- Module param `force_cam` disables power save entirely.
- Power policy tables: `range_0/1/2` and `apm_range_0/1/2`, each mapping abstract power levels to `iwl_powertable_cmd` plus DTIM skip counts.
- Builders: `iwl_static_sleep_cmd()`, `iwl_power_sleep_cam_cmd()`, `iwl_power_build_cmd()`.
- Sender/apply path: `iwl_set_power()`, `iwl_power_set_mode()`, `iwl_power_update_mode()`.
- Init: `iwl_power_initialize()` populates bus PM capability and resets cached command state.

Dependencies:
- Depends on mac80211 power-save flags/DTIM config via `priv->hw->conf`, transport PM support, BT coexistence settings, thermal-throttle state, scan state, and RX chain update logic from `iwl_update_chain_flags()`.

Integration role:
- Produces `POWER_TABLE_CMD` firmware commands and updates driver-side cached sleep commands.
- Called during ALIVE/setup, suspend/WoWLAN, configuration changes, and thermal/power state transitions.

Risks:
- Behavior is table-driven and non-obvious; effective sleep intervals are further adjusted by DTIM period, skip count, listen-interval caps, BT flags, and bus PM.
- Power changes are deferred during scans unless forced, so observed runtime state can temporarily differ from requested policy.
- RX chain updates are coupled to power changes but suppressed during chain-noise calibration.

Study notes:
- Separate “policy selection” (`iwl_power_build_cmd`) from “command normalization/capping” (`iwl_static_sleep_cmd`) and “firmware submission” (`iwl_power_set_mode`).
- Advanced PM (`priv->lib->adv_pm`) switches to the `apm_range_*` tables rather than changing algorithm shape elsewhere.
