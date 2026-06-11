# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v4_0.h

Source group: `group-001364-70d5352197e9`
Grouped report: `Docs/researches/groups/group-001364-70d5352197e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v4_0.h`
- Purpose: public declarations for the VCN 4.0 backend plus its poison-query sub-block enum.
- Important symbols/configuration: `enum amdgpu_vcn_v4_0_sub_block` currently exposes `AMDGPU_VCN_V4_0_VCPU_VCODEC` and `AMDGPU_VCN_V4_0_MAX_SUB_BLOCK`; exports `vcn_v4_0_ip_block`.
- Dependencies: assumes AMDGPU core headers already define the referenced types.
- Integration role: gives external code a stable enum for VCN4 poison-status queries and a handle to the IP block implementation.
- Risks: the enum surface is tiny; adding more sub-blocks later must stay aligned with the query code in the `.c`.
- Study notes: the header matters mostly because RAS code indexes sub-blocks by this enum.
