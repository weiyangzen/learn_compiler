# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_powertune.h

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_powertune.h`
Purpose: public prototypes for Vega20 powertune helpers.

Important symbols/configuration:
- Declares `vega20_set_power_limit`, `vega20_power_control_set_level`, `vega20_validate_power_level_request`.

Dependencies:
- Uses `struct pp_hwmgr`.

Integration role:
- Lets `vega20_hwmgr.c` and other Vega20 sources call powertune helpers without pulling implementation details.

Risks:
- No local guards beyond standard include guard.

Study notes:
- Header is straightforward; the function names match the only three visible powertune entry points.
