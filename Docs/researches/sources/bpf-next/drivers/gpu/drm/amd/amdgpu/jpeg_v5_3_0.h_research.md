# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_3_0.h

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_3_0.h`
- Purpose: minimal header for JPEG `5.3.0`.
- Important symbols: declares `jpeg_v5_3_0_ip_block`; defines a few indirect-programming register IDs like `vcnipJPEG_CGC_GATE`, `vcnipJPEG_CGC_CTRL`, `vcnipJPEG_SYS_INT_EN`, `vcnipUVD_NO_OP`, `vcnipJPEG_DEC_GFX10_ADDR_CONFIG`.
- Dependencies: consumed by the DPG SRAM programming path in `jpeg_v5_3_0.c`.
- Integration role: supplies the compact register ID set needed for SOC24 indirect writes.
- Risks/study notes: the closing comment says `__JPEG_V5_0_0_H__`, which looks like a cosmetic copy-paste mismatch only.
