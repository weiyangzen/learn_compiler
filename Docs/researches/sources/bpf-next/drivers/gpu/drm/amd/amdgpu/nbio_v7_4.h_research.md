# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.h

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.h`
- Purpose: exports the v7.4 function table, flush masks, and RAS descriptor.
- Important symbols: `nbio_v7_4_hdp_flush_reg`, `nbio_v7_4_funcs`, `nbio_v7_4_ras`.
- Dependencies/integration: `soc15_common.h`.
- Risks/study notes: header surface matches the implementation’s broader RAS role.
