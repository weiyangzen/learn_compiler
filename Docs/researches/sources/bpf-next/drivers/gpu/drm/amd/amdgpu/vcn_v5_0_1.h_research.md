# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_1.h

Source group: `group-001365-fee8b046f161`
Grouped report: `Docs/researches/groups/group-001365-fee8b046f161_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_1.h`
- Purpose: small header for VCN 5.0.1 register and RAS sub-block definitions.
- Important symbols/config:
  - `regVCN_RRMT_CNTL` and base index.
  - `enum amdgpu_vcn_v5_0_1_sub_block` with `AMDGPU_VCN_V5_0_1_VCPU_VCODEC`.
  - `extern const struct amdgpu_ip_block_version vcn_v5_0_1_ip_block`.
- Dependencies:
  - Used by the `.c` file for RRMT capability probing and poison-subblock enumeration.
- Integration role:
  - Publishes the VCN 5.0.1 IP block and the sub-block ID namespace used by poison querying.
- Risks:
  - Header guard uses mixed case `__VCN_v5_0_1_H__`; harmless if unique, but inconsistent with nearby headers.
- Study notes:
  - Only the RRMT register and poison enum are exposed here; most feature logic is internal to the `.c`.
