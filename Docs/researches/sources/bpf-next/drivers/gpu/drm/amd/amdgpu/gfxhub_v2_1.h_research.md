# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.h

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.h`
- Purpose: exports the GFXHUB 2.1 function table.
- Important symbol: `extern const struct amdgpu_gfxhub_funcs gfxhub_v2_1_funcs;`
- Dependencies/integration: bound by GMC v10 for 10.3.x GPUs.
- Risks/study notes: simple ABI surface only.
