# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_enums.h

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_enums.h`
Shared DML enum catalog for output encoders/formats, source pixel formats, tiling/swizzle, validation failures, ODM policies, immediate-flip and unbounded-request modes, MALL use, link rates, power-state support, and output type/rate selection. These numeric values are ABI-like: they are consumed across calculator code, pipe structs, and likely generated DML logic, so sparse assignments (`dm_dp2p0 = 5`) and aliasing (`dm_mono_8 = dm_444_8`) matter. Study notes: focus on the enums that cross many layers (`source_format_class`, `odm_combine_mode`, `dm_validation_status`); risk is silent breakage if values change or if newer statuses are not reflected in downstream mappings.
