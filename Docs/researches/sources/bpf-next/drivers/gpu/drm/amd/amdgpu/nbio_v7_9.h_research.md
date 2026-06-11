# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.h

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.h`
- Purpose: exports the v7.9 NBIO flush table, function table, and RAS descriptor.
- Important symbols: `nbio_v7_9_hdp_flush_reg`, `nbio_v7_9_funcs`, `nbio_v7_9_ras`.
- Dependencies/integration: `soc15_common.h`.
- Risks/study notes: this generation’s header surface signals partition/RAS responsibilities that are materially broader than earlier NBIO files.
