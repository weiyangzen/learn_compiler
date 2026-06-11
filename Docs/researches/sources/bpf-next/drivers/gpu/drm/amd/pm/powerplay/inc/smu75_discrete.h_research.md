# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu75_discrete.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu75_discrete.h`
Purpose: discrete SMU7.5 DPM and telemetry layout definitions, extending SMU74-style PLL/AVFS machinery with SCKS thresholds, richer MC timing, AutoWattMan status, and power-sharing state.

Important symbols/configuration: `SMU75_Discrete_GraphicsLevel` adds `ScksStretchThreshVid`; `SMU75_Discrete_MemoryLevel` exposes MCLK FCW/postdiv values; `SMU75_Discrete_MCArbDramTimingTableEntry` grows to five `uint32_t` timing/control words; `SMU75_Discrete_DpmTable` ends with FCW range tables and AVFS/VDROOP tables; `SMU7_PkgPwrLimitScoreboard` adds power-sharing counters and energy accounting; `SMU7_Discrete_AutoWattMan_Status_Table` appears; `SMU75_Discrete_PmFuses` adds versioning and `BtcGbv_CksOff`.

Dependencies/integration role: depends on `smu75.h` and concretizes the tables referenced by `SMU75_Firmware_Header`. It is the most feature-rich SMU7 discrete layout in this subset.

Risks: struct growth is substantial, so any consumer assuming earlier-generation sizes will break; several fields remain opaque (`Reserved`, `padding`, raw thresholds); packed arrays keyed by thermal-loop count and DPM dimensions make silent off-by-one mistakes costly.

Study notes: focus on the evolution from SMU74: SCKS-aware graphics levels, expanded MC timing, AutoWattMan stats, and package-power sharing telemetry are the main deltas.
