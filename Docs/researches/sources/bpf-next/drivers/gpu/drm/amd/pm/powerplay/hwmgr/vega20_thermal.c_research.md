# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_thermal.c

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_thermal.c`
Purpose: Vega20 thermal and fan-control implementation, split between direct THM register programming and SMU fan/RPM control.

Important symbols/configuration:
- `vega20_fan_ctrl_stop_smc_fan_control()` / `vega20_fan_ctrl_start_smc_fan_control()` toggle the `GNLD_FAN_CONTROL` SMU feature.
- `vega20_fan_ctrl_set_fan_speed_pwm()` and `vega20_fan_ctrl_set_fan_speed_rpm()` switch to static hardware mode after disabling SMU fan control.
- `vega20_thermal_get_temperature()` reads `mmCG_MULT_THERMAL_STATUS` and converts the `CTF_TEMP` field to PowerPlay units.
- `vega20_thermal_set_temperature_range()` programs high/low thermal interrupt thresholds, clamping high to software shutdown temperature from parsed PPT data.
- `vega20_thermal_enable_alert()` / `vega20_thermal_disable_alert()` manage THM interrupt enable bits.
- `vega20_thermal_setup_fan_table()` sends `PPSMC_MSG_SetFanTemperatureTarget` from the uploaded `PPTable_t`.
- `vega20_start_thermal_controller()` sequences threshold setup, alert enable, then fan-table programming.

Dependencies:
- THM register macros from `vega20_inc.h`.
- SMU messaging and `vega20_enable_smc_features`.
- `pptable_information->us_software_shutdown_temp` and `PPTable_t.FanTargetTemperature`.

Integration role:
- Serves both low-level thermal alert setup and user-facing fan control callbacks wired in `vega20_hwmgr_funcs`.
- Mixed control model: alerts are direct-register based; fan policy handoff can be either firmware-controlled or manual.

Risks:
- Manual PWM/RPM writes disable SMU fan control, so external callers must restore auto mode explicitly.
- Temperature reading only returns the CTF-derived edge-like value; richer thermal sensors are reported elsewhere via metrics table.
- Interrupt threshold programming depends on PPT shutdown temperature; bad VBIOS data would directly affect alert range.

Study notes:
- Separate “sensor read” and “control” paths: current RPM comes from SMU, PWM duty and THM thresholds come from registers.
- The fan control mode in `vega20_hwmgr.c` simply reflects whether the SMU fan-control feature is enabled.
