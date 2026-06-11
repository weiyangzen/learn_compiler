# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.h

Source group: `group-001345-8ef4e2f15ebe`
Grouped report: `Docs/researches/groups/group-001345-8ef4e2f15ebe_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.h`
- Purpose: public declaration header for GC 12.1 GFXHUB and XCP hooks.
- Important symbols/config: exports `gfxhub_v12_1_funcs` and `gfxhub_v12_1_xcp_funcs`.
- Dependencies: shared AMDGPU declarations.
- Integration role: makes both normal VM-hub operations and partition-aware callbacks visible to other units.
- Risks: minimal, but any signature drift affects both VM and XCP wiring.
- Study notes: the presence of both exports mirrors the split seen in `gfx_v9_4_3.h`.
