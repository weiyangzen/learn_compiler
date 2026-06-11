# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_thermal.h

Source group: `group-001587-d09dd505d329`
Grouped report: `Docs/researches/groups/group-001587-d09dd505d329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_thermal.h`
- Purpose: public declarations and constants for SMU7 thermal/fan code.
- Important symbols/config: alert masks, temperature min/max constants, and fan-control mode constants (`1` for static PWM, `5` for static RPM).
- Dependencies/integration: exposes the callable surface used by the SMU7 hardware-manager layer via `struct pp_hwmgr`, `phm_fan_speed_info`, and `PP_TemperatureRange`.
- Risks/study notes: mostly a declaration header; useful as the index of thermal entry points and the shared constants that make register programming in `smu7_thermal.c` readable.
