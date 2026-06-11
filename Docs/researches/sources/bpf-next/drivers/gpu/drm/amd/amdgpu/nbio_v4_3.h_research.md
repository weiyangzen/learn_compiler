# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.h

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.h`
- Purpose: declaration header for bare-metal/SR-IOV NBIO v4.3 backends and RAS hooks.
- Important symbols: `nbio_v4_3_hdp_flush_reg`, `nbio_v4_3_funcs`, `nbio_v4_3_sriov_funcs`, `nbio_v4_3_ras`.
- Dependencies/integration: shared `soc15_common.h` types only.
- Risks/study notes: interface breadth shows this generation splits bare-metal and SR-IOV policies explicitly.
