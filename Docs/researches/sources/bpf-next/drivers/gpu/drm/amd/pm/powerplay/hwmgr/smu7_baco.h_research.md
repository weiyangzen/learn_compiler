# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_baco.h

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_baco.h`
- Purpose: header for the SMU7 BACO helpers.
- Important symbols: declarations for `smu7_get_bamaco_support()`, `smu7_baco_get_state()`, `smu7_baco_set_state()`.
- Dependencies: `hwmgr.h`, `common_baco.h`.
- Integration role: exposes BACO control to other SMU7/Tonga/Fiji/Polaris power-management code.
- Study notes: function name `get_bamaco_support` appears to preserve an existing typo/API spelling.
