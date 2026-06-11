# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_si.h

Source group: `group-001335-864454a18fea`
Grouped report: `Docs/researches/groups/group-001335-864454a18fea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_si.h`
- Purpose: Southern Islands clear-state table using `u32` rather than `unsigned int`, again exporting context extent arrays and a single `si_cs_data` section list.
- Important symbols/config: `si_SECT_CONTEXT_def_[1..7]` encode default state for depth/scissor/viewport/PS inputs/GS/tessellation/streamout/color targets. Compared with later generations, this file includes `VGT_DMA_BASE_HI` and `VGT_DMA_BASE` in extent 3 and `SPI_WAVE_MGMT_1/2` in extent 2, and its sentinels use `NULL` in the extent/section arrays.
- Dependencies: requires `u32`, `struct cs_extent_def`, `struct cs_section_def`, `SECT_CONTEXT`, and `SECT_NONE` from surrounding AMDGPU headers. No include guard is visible.
- Integration role: platform-specific data source for SI register-context initialization. The final directory is `{si_SECT_CONTEXT_defs, SECT_CONTEXT}` followed by `{NULL, SECT_NONE}`.
- Risks: same generated-table fragility as the other clear-state headers. SI/VI/GFX9 are similar enough that cross-copy mistakes are plausible, but the offsets/counts are not identical. Lack of include guard remains a compile-time risk.
- Study notes: use this as the earliest visible template. Many later files preserve the same shape while adding generation-specific fields and high-address extensions.
