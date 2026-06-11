# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_0.h

Source group: `group-001358-6e4f3c38ad0d`
Grouped report: `Docs/researches/groups/group-001358-6e4f3c38ad0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_0.h`
- Purpose: Minimal public declaration header for SDMA 7.0.
- Important symbols/config:
  - Exports `sdma_v7_0_ip_funcs`.
  - Exports `sdma_v7_0_ip_block`.
- Dependencies:
  - Assumes consumers already see definitions of `struct amd_ip_funcs` and `struct amdgpu_ip_block_version`.
- Integration role:
  - Lets other AMDGPU compilation units reference the SDMA 7.0 IP block descriptor without including the implementation file.
- Risks:
  - No local includes or compile-time guards beyond the header guard; correct inclusion order depends on surrounding AMDGPU headers.
- Study notes:
  - This header is intentionally thin; all substantive behavior lives in `sdma_v7_0.c`.
