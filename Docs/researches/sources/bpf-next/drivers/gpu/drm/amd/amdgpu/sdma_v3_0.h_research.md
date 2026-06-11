# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v3_0.h

Source group: `group-001356-28b656a820f0`
Grouped report: `Docs/researches/groups/group-001356-28b656a820f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v3_0.h`
- Purpose: tiny declaration header for the v3 SDMA IP blocks.
- Important symbols: exports `sdma_v3_0_ip_block` and `sdma_v3_1_ip_block` as `struct amdgpu_ip_block_version`.
- Integration role: lets ASIC-specific setup code reference the v3 SDMA implementation without pulling in the `.c` file directly.
- Study note: no private structs or helpers are exposed; this header is purely an external registration surface.
