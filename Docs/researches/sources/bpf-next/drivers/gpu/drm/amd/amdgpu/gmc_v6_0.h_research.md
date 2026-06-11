# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v6_0.h

Source group: `group-001347-bb199053667e`
Grouped report: `Docs/researches/groups/group-001347-bb199053667e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v6_0.h`
- Purpose: minimal public header for the GMC v6 IP block; it only exposes `gmc_v6_0_ip_block` for registration elsewhere.
- Important symbols/dependencies: depends on the definition of `struct amdgpu_ip_block_version` from broader AMDGPU headers; no local config or logic.
- Integration/risk/study notes: this file is purely an ABI declaration point. Any version/feature behavior must be studied in the corresponding `.c` file, which is not included here.
