# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_resource_mgmt.h

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_resource_mgmt.h`
- Purpose: declaration header for DC pipe mapping.
- Important symbols: `dml2_map_dc_pipes`.
- Dependencies: `dml2_dc_types.h` plus forward declarations for wrapper context/mapping/config structs.
- Integration role: consumed by wrapper/resource-management code that needs to materialize DML decisions into DC pipe topology.
- Risks/study notes: single exported function hides a large amount of mutable state and callback dependency.
