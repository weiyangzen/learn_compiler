# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.h

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.h`
- Purpose: exports NBIO v7.11 function and flush tables, plus a RAS-function extern.
- Important symbols: `nbio_v7_11_hdp_flush_reg`, `nbio_v7_11_funcs`, `nbio_v7_11_ras_funcs`.
- Dependencies/integration: `soc15_common.h`.
- Risks/study notes: the visible implementation set here is incomplete relative to the header because no `nbio_v7_11_ras_funcs` definition appears in this prompt subset.
