# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_smu.h

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_smu.h`
- Purpose: defines the DCN3.15 SMU ABI for DPM clocks, watermark rows, and idle optimization bits.
- Important symbols: `DpmClocks_315_t`, `DfPstateTable_t`, `WatermarkRowGeneric_t`, `WM_CLOCK_e`, `TABLE_WATERMARKS`, `TABLE_DPMCLOCKS`, `union display_idle_optimization_u`.
- Dependencies: `os_types.h` for base types and `union large_integer`.
- Integration role: describes the exact table layouts exchanged with PMFW and consumed by `dcn315_clk_mgr_helper_populate_bw_params`.
- Risks: ABI-sensitive fixed-size arrays and enums. Prototype `dcn315_smu_request_voltage_via_phyclk` is declared here but not implemented in the visible `.c`, so consumers must not rely on it from this subset.
- Study notes: compared with 3.14/3.16, this header is self-contained rather than importing a generated SMU interface header.
