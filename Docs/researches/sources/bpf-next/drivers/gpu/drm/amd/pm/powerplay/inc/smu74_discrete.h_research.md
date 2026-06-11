# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu74_discrete.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu74_discrete.h`
Purpose: discrete SMU7.4 DPM/firmware payload definitions, with stronger AVFS and PLL-programming support than older discrete headers.

Important symbols/configuration: `sclkFcwRange_t`, `SMU_SclkSetting`, and `SMU74_Discrete_GraphicsLevel`/`ACPILevel` now embed explicit PLL/FCW programming info rather than just frequencies and register snapshots. `SMU74_Discrete_DpmTable` adds `DisplayWatermark[mclk][sclk]`, thermal/fan start-stop fields, AVFS/GB droop tables, and PLL-range tables. `SMU7_GfxCuPgScoreboard` appears here, exposing CU power-gating runtime state.

Dependencies/integration role: builds on `smu74.h` types/constants and is likely the concrete blob located via `SMU74_Firmware_Header`. It bridges high-level DPM policy to exact clock-programming parameters and AVFS calibration tables.

Risks: this file mixes policy, telemetry, board parameters, and hardware programming coefficients in one packed layout; FCW/PLL tables are numerically brittle; duplicated `#pragma pack(pop)` at end plus earlier `push` requires careful inclusion discipline; DIDT/Vdroop masks at the bottom are easy to misuse because they are raw bit constants.

Study notes: this is a good entry point for understanding the SMU shift from “frequency target tables” to “frequency plus exact synthesizer programming tables.” The CU PG scoreboard and AVFS tables show new runtime control surfaces.
