# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.h

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.h`
- Purpose: declaration surface for the NBIF v6.3.1 implementation.
- Important symbols: externs for `nbif_v6_3_1_hdp_flush_reg`, `nbif_v6_3_1_funcs`, `nbif_v6_3_1_ras`.
- Dependencies/integration: includes `soc15_common.h` for shared NBIO/NBIO-RAS types; consumed by ASIC family code that selects this backend.
- Risks/study notes: header is thin and stable; correctness depends entirely on matching struct definitions in shared headers and the C file exports.
