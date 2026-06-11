# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/polaris_baco.h

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/polaris_baco.h`
- Purpose: declaration header for Polaris BACO support.
- Important symbols/configuration: includes `smu7_baco.h`; exports `polaris_baco_set_state()`.
- Dependencies: SMU7 BACO enum/types and `pp_hwmgr`.
- Integration role: enables backend code to call Polaris-specific BACO state transitions.
- Risks: none beyond normal prototype/header drift concerns.
- Study notes: implementation details are entirely in `polaris_baco.c`.
