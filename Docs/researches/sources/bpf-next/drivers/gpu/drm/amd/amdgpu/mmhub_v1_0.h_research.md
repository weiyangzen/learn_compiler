# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.h

Source group: `group-001351-5db2532b0ff9`
Grouped report: `Docs/researches/groups/group-001351-5db2532b0ff9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.h`
- Purpose: declares `mmhub_v1_0_funcs` and `mmhub_v1_0_ras`.
- Integration/risk: header is purely linkage surface; consumers rely on the exact struct layouts from common AMDGPU headers.
