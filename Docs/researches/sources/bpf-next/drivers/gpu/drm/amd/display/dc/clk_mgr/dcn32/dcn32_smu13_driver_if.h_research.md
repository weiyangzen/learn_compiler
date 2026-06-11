# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_smu13_driver_if.h

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_smu13_driver_if.h`
- Purpose: compact SMU13 driver-interface definitions used by the DCN3.2 clock manager for PPCLK IDs and watermark table layout.
- Important symbols: `PPCLK_e`, `WatermarkRowGeneric_t`, `WatermarksExternal_t`, `TABLE_*` IDs, `SMU13_DRIVER_IF_VERSION`.
- Dependencies: none visible.
- Integration role: provides the ABI for DPM clock queries and watermark table transfer in DCN3.2.
- Risks: ABI-sensitive enum ordering, especially `PPCLK_*` values used in SMU hard-min/max messages.
- Study notes: `PPCLK_DTBCLK` and `PPCLK_UCLK/FCLK` are the key IDs referenced throughout `dcn32_clk_mgr.c`.
