# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/dcn_calcs.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/dcn_calcs.h`
- DCN-era bandwidth/clock/watermark calculation interface, centered around DML and a very large float-based working set.
- Key structures are `struct dcn_bw_internal_vars`, `struct dcn_soc_bounding_box`, `struct dcn_ip_params`, plus APIs like `dcn_validate_bandwidth()`, `dcn_get_soc_clks()`, PPLIB sync/update helpers, and `swizzle_mode_to_macro_tile_size()`. Defaults are exposed via `dcn10_soc_defaults` and `dcn10_ip_defaults`.
- Integration/risk notes: consumed through `dc_state.dcn_bw_vars` and `bw_context`; depends on `display_mode_lib.h`. Risks are extreme state size, many unit-sensitive float fields, and duplicated/near-duplicated members that make regression-prone manual updates likely.
