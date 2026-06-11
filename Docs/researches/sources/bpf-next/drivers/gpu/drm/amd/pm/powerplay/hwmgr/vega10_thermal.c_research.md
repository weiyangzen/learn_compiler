# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_thermal.c

Source group: `group-001589-50cdaaf19ff7`
Grouped report: `Docs/researches/groups/group-001589-50cdaaf19ff7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_thermal.c`
- Purpose: Vega10 thermal and fan-control implementation. It handles temperature reads, alert programming, fan speed reads/writes in PWM or RPM, and SMU-backed fan control setup.
- Important symbols/configuration: entry points include `vega10_thermal_get_temperature`, `vega10_start_thermal_controller`, `vega10_thermal_stop_thermal_controller`, `vega10_fan_ctrl_*`, and `vega10_enable_mgpu_fan_boost`. Internal helpers manage SMU feature toggling for `GNLD_FAN_CONTROL` and `GNLD_FW_CTF`.
- Fan control behavior: PWM reads derive an 0..255 value from `FDO_PWM_DUTY / FMAX_DUTY100`; RPM reads use either `PPSMC_MSG_GetCurrentRpm` or a tachometer-period formula. Manual PWM/RPM writes force static mode and disable SMU fan control first when microcode fan control is active. Reset restores either SMC control or default register mode.
- Thermal setup: `vega10_thermal_set_temperature_range()` bounds alert limits using firmware limits from `tdp_table` and programs `mmTHM_THERMAL_INT_CTRL`. `vega10_thermal_initialize()` configures tach edges-per-rev and PWM response rate. `vega10_thermal_enable_alert()` / `disable_alert()` toggle the firmware CTF SMU feature and interrupt enables.
- Dependencies/integration: uses THM SOC15 registers, `PPTable_t` fan fields in the SMC state table, `smum_smc_table_manager()` to push updated fan tables, and parser-produced `tdp_table`/fan parameters in `hwmgr->thermal_controller`.
- Risks: mixed unit conventions require care: PWM APIs use 0..255, RPM limits come from firmware tables, and temperatures are scaled by `PP_TEMPERATURE_UNITS_PER_CENTIGRADES`. `vega10_fan_ctrl_set_default_mode()` writes `hwmgr->tmin << SHIFT` into `REG_SET_FIELD`, which already expects an unshifted field value, so this path merits scrutiny. Several helpers ignore SMU message return codes and return `0` unconditionally.
- Study notes: the file supports two fan-control models simultaneously: direct register programming and SMU microcode fan control. The runtime path chosen depends on platform caps and SMU feature support detected earlier.
