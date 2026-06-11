# Research: sources/bpf-next/drivers/gpu/drm/radeon/vce.h

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/vce.h`
- Purpose: private header exposing VCE MGCG toggles for v1.0 and v2.0 blocks.
- Important symbols/configuration: only forward declarations plus two enable/disable entry points.
- Dependencies/integration: included by Trinity DPM so power-state changes can toggle VCE clock gating while changing encode clocks.
- Risks: interface is minimal and versioned only by function name; caller must already know which implementation matches the ASIC.
- Study notes: use this as the link between DPM code and VCE block files.
