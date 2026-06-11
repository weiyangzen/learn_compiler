# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.h

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.h`
- Purpose: public declarations for the GFXHUB 1.2 backend and its XCP hooks.
- Important symbols: `gfxhub_v1_2_funcs`, `gfxhub_v1_2_xcp_funcs`.
- Dependencies/integration: consumed by GMC/XCP setup code to bind VM/GART behavior to this IP version.
- Risks/study notes: the extra XCP export shows this generation supports instance-mask scoped suspend/resume beyond the normal gfxhub function table.
