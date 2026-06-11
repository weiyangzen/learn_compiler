# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.h

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.h`
- Purpose: exports the NBIO v2.3 flush table and function table.
- Important symbols: `nbio_v2_3_hdp_flush_reg`, `nbio_v2_3_funcs`.
- Dependencies/integration: only depends on `soc15_common.h`; included by family glue such as Navi common code.
- Risks/study notes: no RAS extern here, matching the implementation scope.
