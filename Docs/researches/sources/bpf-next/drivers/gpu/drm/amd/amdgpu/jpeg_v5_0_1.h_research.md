# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_1.h

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_1.h`
- Purpose: local register-offset/header companion for `jpeg_v5_0_1.c`.
- Important symbols: declares `jpeg_v5_0_1_ip_block`; defines JRBC per-pipe register offsets, JMI stall/drop/reset-control registers, `regVCN_RRMT_CNTL`, and the `amdgpu_jpeg_v5_0_1_sub_block` enum used by poison-status queries.
- Dependencies: meant to be consumed with `soc15` access macros and generated VCN/JPEG register definitions.
- Integration role: supplies offsets for rings `0..9` and sub-block IDs needed by the RAS code path.
- Risks/study notes: mostly constant data; the main thing to inspect is how the split base-index/offset values correspond to `jpeg_v5_0_1_core_reg_offset()` in the `.c` file.
