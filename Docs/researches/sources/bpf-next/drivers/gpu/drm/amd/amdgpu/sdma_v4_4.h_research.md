# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.h

Source group: `group-001356-28b656a820f0`
Grouped report: `Docs/researches/groups/group-001356-28b656a820f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.h`
- Purpose: declaration header for the SDMA v4.4 RAS helper object.
- Important symbols: exports mutable `sdma_v4_4_ras` as `struct amdgpu_sdma_ras`.
- Integration role: included by `sdma_v4_0.c` so it can assign the v4.4-specific RAS backend during early init.
- Study note: no IP block descriptor is declared here because the main execution path still lives in `sdma_v4_0.c`.
