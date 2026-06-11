# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.h

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.h`
- Purpose: declaration of the DCN4.2 factory.
- Important symbols: `dal_irq_service_dcn42_create`.
- Dependencies: includes `../dce110/irq_service_dce110.h` rather than the local base header.
- Integration role: exposes the constructor for higher-level ASIC selection code.
- Risks/study notes: unusual include choice may leak more definitions than necessary and diverges from the pattern used by most sibling headers.
