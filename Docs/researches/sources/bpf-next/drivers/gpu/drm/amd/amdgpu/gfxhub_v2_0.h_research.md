# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.h

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.h`
- Purpose: exports the GFXHUB 2.0 function table.
- Important symbol: `extern const struct amdgpu_gfxhub_funcs gfxhub_v2_0_funcs;`
- Dependencies/integration: selected by `gmc_v10_0_set_gfxhub_funcs` for non-10.3.x GC IPs.
- Risks/study notes: no behavior here; useful to trace version dispatch.
