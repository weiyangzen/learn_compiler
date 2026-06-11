# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_hwmgr.h

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_hwmgr.h`
- Purpose: data-model header for the SMU10 Raven backend.
- Important symbols:
  - Core backend structs: `smu10_power_level`, `smu10_uvd_clocks`, `smu10_power_state`, `smu10_voltage_dependency_table`, `smu10_clock_voltage_information`, `smu10_hwmgr`.
  - Constants for hardware power levels, scoreboard bits, UMD pstate target clocks, and DPM flags.
  - Helper enums/bitfields such as `enum smu10_pstate_previous_action` and `struct pp_disable_nbpslo_flags`.
- Dependencies: `hwmgr.h`, `smu10_inc.h`, `smu10_driver_if.h`, `rv_ppsmc.h`.
- Integration role: shared contract between `smu10_hwmgr.c` and the rest of the powerplay framework; encodes both software state and SMU-facing table content.
- Risks/study notes: many fields represent cached firmware state and driver policy simultaneously; the distinction matters when tracing bugs involving resume, manual overdrive, or display clock constraints.
