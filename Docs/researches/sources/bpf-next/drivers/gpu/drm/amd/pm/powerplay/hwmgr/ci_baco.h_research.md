# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ci_baco.h

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ci_baco.h`
- Purpose: minimal declaration header for CI BACO support.
- Important symbols/configuration: includes `smu7_baco.h` and exports `ci_baco_set_state(struct pp_hwmgr *, enum BACO_STATE)`.
- Dependencies: depends on the SMU7 BACO state enum/types.
- Integration role: lets the relevant SMU7/hwmgr backend call the CI BACO implementation.
- Risks: none in the header itself beyond standard prototype drift risk.
- Study notes: thin wrapper; the real content is entirely in `ci_baco.c`.
