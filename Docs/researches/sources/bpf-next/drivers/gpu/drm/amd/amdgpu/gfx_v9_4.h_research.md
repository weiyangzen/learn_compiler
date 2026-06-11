# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4.h

Source group: `group-001344-106786513131`
Grouped report: `Docs/researches/groups/group-001344-106786513131_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4.h`
- Purpose: minimal public header for the GFX9.4 RAS object.
- Important symbol: `extern struct amdgpu_gfx_ras gfx_v9_4_ras;`
- Dependencies: expects surrounding code to know `struct amdgpu_gfx_ras`.
- Integration role: lets other amdgpu code register or reference the GFX9.4-specific RAS implementation without exposing internals.
- Risks: none in-file beyond being a very thin ABI contract.
- Study note: this header is effectively the export surface for `gfx_v9_4.c`.
