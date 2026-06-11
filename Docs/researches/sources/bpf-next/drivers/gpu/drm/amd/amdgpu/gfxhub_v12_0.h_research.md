# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.h

Source group: `group-001345-8ef4e2f15ebe`
Grouped report: `Docs/researches/groups/group-001345-8ef4e2f15ebe_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.h`
- Purpose: public declaration header for the GC 12.0 GFXHUB function table.
- Important symbols/config: exports `gfxhub_v12_0_funcs`.
- Dependencies: shared AMDGPU declarations only.
- Integration role: provides the bind point for ASIC-specific VM hub selection.
- Risks: minimal.
- Study notes: no logic here; all behavior lives in the `.c`.
