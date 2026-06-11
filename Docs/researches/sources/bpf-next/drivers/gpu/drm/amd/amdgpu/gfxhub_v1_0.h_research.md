# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.h

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.h`
- Purpose: minimal interface header for GFXHUB 1.0, exporting `gfxhub_v1_0_funcs`.
- Important symbol: `extern const struct amdgpu_gfxhub_funcs gfxhub_v1_0_funcs;` is the versioned function table consumed by higher-level GMC setup.
- Dependencies/integration: depends on `struct amdgpu_gfxhub_funcs` being defined elsewhere; this header is purely a linkage point.
- Risks/study notes: no local behavior here, so review must happen in the matching implementation file; useful as a map of versioned hub backends.
