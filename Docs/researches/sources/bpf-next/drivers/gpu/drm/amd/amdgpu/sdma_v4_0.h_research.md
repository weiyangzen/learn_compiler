# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.h

Source group: `group-001356-28b656a820f0`
Grouped report: `Docs/researches/groups/group-001356-28b656a820f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.h`
- Purpose: public declaration header for SDMA v4.0 implementation objects.
- Important symbols: exports `sdma_v4_0_ip_funcs` and `sdma_v4_0_ip_block`.
- Integration role: consumers can bind directly to the IP-function table or to the versioned IP block descriptor.
- Study note: unlike the v3 header, this one exposes both the raw `amd_ip_funcs` table and the wrapped `amdgpu_ip_block_version`.
