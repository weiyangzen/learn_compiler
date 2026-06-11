# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_thermal.c

Source group: `group-001590-f28fed2328b6`
Grouped report: `Docs/researches/groups/group-001590-f28fed2328b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_thermal.c`
Purpose: Vega12 thermal/fan control implementation. It reads edge temperature registers, programs thermal interrupt thresholds, enables/disables alerts, proxies current RPM reads through SMU, and starts/stops SMC fan control.

Important symbols/configuration:
- Sensor read helpers: `vega12_get_current_rpm()`, `vega12_thermal_get_temperature()`.
- Fan capability/reporting API: `vega12_fan_ctrl_get_fan_speed_info()`, `vega12_fan_ctrl_get_fan_speed_rpm()`, reset/start/stop fan control functions.
- Alert programming: `vega12_thermal_set_temperature_range()`, `vega12_thermal_enable_alert()`, `vega12_thermal_disable_alert()`.
- Thermal startup sequence: `vega12_start_thermal_controller()`.

Dependencies:
- Uses THM register macros via `vega12_inc.h` and `soc15_common.h`.
- Uses SMU messages like `PPSMC_MSG_GetCurrentRpm` and `PPSMC_MSG_SetFanTemperatureTarget`.
- Reads shutdown temperature from `struct phm_ppt_v3_information`.

Integration role:
- Connected into the main hwmgr vtable for temperature sensors, fan info/reset, controller start/stop, and alert disable.
- The fan target comes from the already-uploaded `data->smc_state_table.pp_table`.

Risks:
- `vega12_enable_fan_control_feature()` and `vega12_disable_fan_control_feature()` are compiled out, so start/stop paths effectively succeed without toggling SMU feature state.
- Temperature read path only returns edge temp from `mmCG_MULT_THERMAL_STATUS`; hotspot/HBM come from metrics elsewhere.
- Range programming clamps to software shutdown temp and hardcoded alert min/max; incorrect PPT values directly affect alert behavior.

Study notes:
- Thermal policy is split: register-based edge alerting here, richer telemetry via SMU metrics in `vega12_hwmgr.c`.
- Fan control is thin and firmware-centric; the driver mostly selects modes and target temperature.
