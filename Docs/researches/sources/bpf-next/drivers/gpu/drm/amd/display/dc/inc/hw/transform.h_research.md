# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/transform.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/transform.h`
- Purpose: abstraction for DPP/transform operations: scaling, gamut remap, line-buffer config, regamma/degamma, and some IPP-style helpers.
- Important symbols: colorimetry and quantization enums, scaling structs (`scaler_data`, `scaling_ratios`, `line_buffer_params`), `transform`, `transform_funcs`, filter-table accessors, and `dpp_caps`.
- Dependencies/integration: includes `hw_shared.h`, `dc_hw_types.h`, `fixed31_32.h`, and SPL scaler types; consumed by higher layers building scaling params and color pipelines.
- Risks/study notes: interface spans both geometric scaling and color processing, so setup order matters; `dpp_caps` embeds a function pointer for line-buffer partition calculation, showing capability-dependent math is delegated rather than uniform.
