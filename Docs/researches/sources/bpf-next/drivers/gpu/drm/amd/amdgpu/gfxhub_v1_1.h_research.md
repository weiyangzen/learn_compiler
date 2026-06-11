# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.h

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.h`
- Purpose: declares the XGMI info helper for GFXHUB 1.1.
- Important symbol: `int gfxhub_v1_1_get_xgmi_info(struct amdgpu_device *adev);`
- Dependencies/integration: requires `struct amdgpu_device`; consumed by later code such as `gfxhub_v1_2.c`, which includes this header.
- Risks/study notes: header exposes only one narrow helper, signaling that most v1.1 logic is probably shared or elsewhere.
