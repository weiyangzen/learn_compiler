# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_clk_mgr.h

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_clk_mgr.h`
- Purpose: public internal header for the DCN3.5 display clock manager. It defines the per-ASIC manager wrapper and the SMU watermark/SS metadata carried by that manager.
- Important symbols:
  - `NUM_CLOCK_SOURCES 5` sizes the spread-spectrum table.
  - `struct dcn35_smu_watermark_set` pairs a GPU-memory watermark buffer with its `large_integer` MC address.
  - `struct dcn35_ss_info_table` stores one divider plus per-clock-source SS percentages.
  - `struct clk_mgr_dcn35` extends `clk_mgr_internal` with the SMU watermark set.
- Dependencies: `clk_mgr_internal.h` plus forward-declared `dc_context`, `dc_state`, `pp_smu_funcs`, `dccg`, `dcn35_watermarks`.
- Integration role: declaration point for DCN3.5/DCN3.51 construction, init/update, destroy, clock-state comparison, and the `dcn35_disable_otg_wa` helper used by later generations.
- Risks: this header exposes two constructor variants (`dcn35_*` and `dcn351_*`) but the data-layout differences live elsewhere; callers must pair the correct constructor with the correct PMFW table definition.
- Study notes: `dcn35_disable_otg_wa` is the only explicitly exported workaround hook here, which signals cross-file coupling into update sequencing.
