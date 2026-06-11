# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_thermal.h

Source group: `group-001589-50cdaaf19ff7`
Grouped report: `Docs/researches/groups/group-001589-50cdaaf19ff7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_thermal.h`
- Purpose: public thermal/fan-control interface for Vega10.
- Important symbols/configuration: `struct vega10_temperature` groups multiple sensor classes; alert and temperature bound macros define expected ranges; `FDO_PWM_MODE_STATIC` and `FDO_PWM_MODE_STATIC_RPM` match hardware fan-control modes.
- Integration role: exposes the fan-control and thermal-controller functions implemented in `vega10_thermal.c`.
- Dependencies: includes `hwmgr.h` for shared PowerPlay types such as `pp_hwmgr`, `phm_fan_speed_info`, and `PP_TemperatureRange`.
- Risks: this header reflects hardware-specific mode values and temperature limits; consumers must keep units straight with the implementation.
- Study notes: `struct vega10_temperature` is declared here but the visible `.c` file only reads edge temperature directly.
