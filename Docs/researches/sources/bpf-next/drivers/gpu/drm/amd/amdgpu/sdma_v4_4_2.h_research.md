# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_4_2.h

Source group: `group-001356-28b656a820f0`
Grouped report: `Docs/researches/groups/group-001356-28b656a820f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_4_2.h`
- Purpose: public declaration header for the SDMA v4.4.2 implementation and its XCP hooks.
- Important symbols: exports `sdma_v4_4_2_ip_funcs`, `sdma_v4_4_2_ip_block`, and `sdma_v4_4_2_xcp_funcs`.
- Integration role: allows the core driver to register the SDMA block normally and to attach partition-aware suspend/resume callbacks where XCP is used.
- Study note: this is the only header in the set that exposes both IP block metadata and a secondary control surface (`amdgpu_xcp_ip_funcs`).
