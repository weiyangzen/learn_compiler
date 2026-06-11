# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/fiji_baco.h

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/fiji_baco.h`
- Purpose: declaration header for Fiji BACO support.
- Important symbols/configuration: includes `smu7_baco.h`; exports `fiji_baco_set_state()`.
- Dependencies: SMU7 BACO types and `pp_hwmgr`.
- Integration role: enables backend wiring from SMU7/hwmgr code into Fiji-specific BACO logic.
- Risks: minimal; standard prototype-only header.
- Study notes: another thin facade around the implementation file.
