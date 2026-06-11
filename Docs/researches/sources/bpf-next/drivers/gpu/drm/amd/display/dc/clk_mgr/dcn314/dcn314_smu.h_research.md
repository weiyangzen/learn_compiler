# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_smu.h

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_smu.h`
- Purpose: SMU-facing ABI definitions for DCN3.14 clock/DPM/watermark data.
- Important symbols: `DpmClocks314_t`, `DfPstateTable314_t`, `WCK_RATIO_e`, `struct dcn314_watermarks`, `struct dcn314_smu_dpm_clks`, `union display_idle_optimization_u`, and all SMU function prototypes.
- Dependencies: includes `smu13_driver_if_v13_0_4.h` for shared PMFW types/constants.
- Integration role: defines the in-memory layout transferred between driver and SMU, especially DPM tables and watermark rows.
- Risks: ABI-sensitive layout; field sizes/order must match firmware exactly. `WckRatio` interpretation directly affects memory-speed derivation in the clock manager.
- Study notes: read alongside `dcn314_clk_mgr_helper_populate_bw_params`; that function consumes this table almost field-for-field.
