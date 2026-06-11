# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_thermal.c

Source group: `group-001587-d09dd505d329`
Grouped report: `Docs/researches/groups/group-001587-d09dd505d329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_thermal.c`
- Purpose: SMU7 thermal and fan-control implementation, covering temperature reads, fan PWM/RPM control, thermal alerts, and SMC-managed fan policy startup/shutdown.
- Important symbols/config: PWM is normalized to `0..255`; static fan modes use `FDO_PWM_MODE_STATIC` and `FDO_PWM_MODE_STATIC_RPM`; `smu7_thermal_get_temperature()` reads `CTF_TEMP` and clamps the “below valid range” flag to `SMU7_THERMAL_MAXIMUM_TEMP_READING`.
- Key logic: getters/setters convert between tach/PWM registers and user-visible values; `smu7_fan_ctrl_set_static_mode()` caches default fan mode/TMIN before forcing manual mode; `smu7_start_thermal_controller()` initializes tach/PWM response, programs alert thresholds, enables SMU thermal interrupts/AVFS, builds the fan table, and starts SMC fan control.
- Dependencies/integration: relies on `PHM_*_INDIRECT_FIELD` macros, `amdgpu_asic_get_xclk()`, SMU messages like `PPSMC_StartFanControl`, `PPSMC_MSG_EnableZeroRpm`, and hwmgr callbacks for max fan output.
- Risks/study notes: manual mode zeroes `TMIN` and depends on later restoration; several “no fan” paths return success rather than an error; `smu7_thermal_start_smc_fan_control()` ignores the return value from the underlying start call.
