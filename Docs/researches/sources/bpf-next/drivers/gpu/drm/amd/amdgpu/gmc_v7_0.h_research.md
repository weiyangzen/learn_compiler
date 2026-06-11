# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v7_0.h

Source group: `group-001347-bb199053667e`
Grouped report: `Docs/researches/groups/group-001347-bb199053667e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v7_0.h`
- Purpose: exports the v7 IP block descriptors `gmc_v7_0_ip_block` and `gmc_v7_4_ip_block`.
- Important symbols/dependencies: declaration-only header around `struct amdgpu_ip_block_version`.
- Integration/risk/study notes: version split is header-visible, but both variants share the same implementation in the visible `.c` file.
