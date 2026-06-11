# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_5.h

Source group: `group-001365-fee8b046f161`
Grouped report: `Docs/researches/groups/group-001365-fee8b046f161_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_5.h`
- Purpose: minimal declaration header for VCN 4.0.5.
- Important symbols/config:
  - `enum amdgpu_vcn_v4_0_5_sub_block` currently exposes only `AMDGPU_VCN_V4_0_5_VCPU_VCODEC`.
  - `extern const struct amdgpu_ip_block_version vcn_v4_0_5_ip_block`.
- Dependencies:
  - Intended for other AMDGPU compilation units that need the IP block registration or sub-block IDs.
- Integration role:
  - Provides the public name for the VCN 4.0.5 IP block object.
- Risks:
  - The sub-block enum is very small; any future RAS/poison expansion would need matching updates elsewhere.
- Study notes:
  - This file is mostly an interface anchor; nearly all behavior lives in the `.c`.
