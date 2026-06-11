# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_2.h

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_2.h`
- Purpose: register-offset/header companion for `jpeg_v5_0_2.c`.
- Important symbols: declares `jpeg_v5_0_2_ip_block`; defines JRBC/JMI/reset-control offsets and `amdgpu_jpeg_v5_0_2_sub_block`.
- Dependencies: used with `soc15` register macros and JPEG/VCN generated headers.
- Integration role: provides the offset constants consumed by ring-pointer, reset, and idle logic in the C file.
- Risks/study notes: functionally the same shape as the `5.0.1` header; review together when comparing revisions.
