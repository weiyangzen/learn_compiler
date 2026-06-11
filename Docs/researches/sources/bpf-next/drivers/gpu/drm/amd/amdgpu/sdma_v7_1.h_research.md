# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.h

Source group: `group-001358-6e4f3c38ad0d`
Grouped report: `Docs/researches/groups/group-001358-6e4f3c38ad0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.h`
- Purpose: Public declaration header for SDMA 7.1 objects, including XCP hooks.
- Important symbols/config:
  - Exports `sdma_v7_1_ip_funcs`.
  - Exports `sdma_v7_1_ip_block`.
  - Exports `sdma_v7_1_xcp_funcs`.
- Dependencies:
  - Requires external visibility of `struct amd_ip_funcs`, `struct amdgpu_ip_block_version`, and `struct amdgpu_xcp_ip_funcs`.
- Integration role:
  - Allows other AMDGPU subsystems to bind both the standard IP block descriptor and the instance-mask-based XCP suspend/resume callbacks.
- Risks:
  - Same as `sdma_v7_0.h`: header is declaration-only, so correctness depends on consistent upstream type definitions and include ordering.
- Study notes:
  - Presence of `sdma_v7_1_xcp_funcs` is the main difference from the 7.0 header and signals explicit cross-chip-partition lifecycle support.
