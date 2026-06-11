# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.h

Source group: `group-001345-8ef4e2f15ebe`
Grouped report: `Docs/researches/groups/group-001345-8ef4e2f15ebe_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.h`
- Purpose: public declaration header for the GC 11.5.0 GFXHUB function table.
- Important symbols/config: exports `gfxhub_v11_5_0_funcs`.
- Dependencies: relies on shared AMDGPU type definitions.
- Integration role: lets ASIC-specific setup code bind the correct VM hub implementation.
- Risks: minimal; symbol contract only.
- Study notes: use this as the narrow entry point into the larger `.c` implementation.
