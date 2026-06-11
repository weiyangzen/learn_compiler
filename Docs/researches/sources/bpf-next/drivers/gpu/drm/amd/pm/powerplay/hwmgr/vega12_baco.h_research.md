# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_baco.h

Source group: `group-001589-50cdaaf19ff7`
Grouped report: `Docs/researches/groups/group-001589-50cdaaf19ff7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_baco.h`
- Purpose: minimal public header for Vega12 BACO control.
- Important symbols/configuration: includes `smu9_baco.h` for `enum BACO_STATE` and declares `vega12_baco_set_state()`.
- Integration role: lets the rest of the Vega12 power-management stack request BACO in/out transitions through a single function.
- Dependencies: requires `pp_hwmgr` and BACO state definitions from the SMU9 BACO layer.
- Risks: none in the header itself beyond depending on the exact `enum BACO_STATE` contract.
- Study notes: the small surface area matches the implementation: all BACO complexity lives in the `.c` command tables, not the API.
