# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_clk_mgr.c

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_clk_mgr.c`
- Purpose: DCN3.14 clock-manager implementation for display clocks, power-state transitions, watermark upload, and SMU/DMCUB coordination.
- Important symbols: `dcn314_update_clocks`, `dcn314_init_clocks`, `dcn314_clk_mgr_construct`, `dcn314_clk_mgr_helper_populate_bw_params`, `dcn314_build_watermark_ranges`, `dcn314_get_active_display_cnt_wa`, `dcn314_disable_otg_wa`. Static data includes `dcn314_bw_params`, DDR5/LPDDR5 watermark tables, SSC LUT, dummy SMU tables, and hardcoded register base maps.
- Dependencies: internal clock manager helpers (`should_set_clock`, `TO_CLK_MGR_INTERNAL`), older generation helpers (`dce12_get_dp_ref_freq_khz`, `dcn20_update_clocks_update_dpp_dto`, `dcn31_get_dtb_ref_freq_khz`, `dce_adjust_dp_ref_freq_for_ss`), SMU API in `dcn314_smu.*`, DMUB command transport, BIOS `integrated_info`, GPU memory alloc/free helpers, link encoder and timing generator callbacks.
- Integration role: translates bandwidth results in `context->bw_ctx.bw.dcn.clk` into SMU hard-min clock requests, toggles `dtbclk` and Z-state policy, updates DPP DTO ordering around DPPCLK changes, and uploads watermark/DPM-derived clock tables for PMFW use.
- Risks: mutates `new_clocks->dppclk_khz` in place to enforce a 100 MHz floor; relies on several workarounds for TMDS/OTG and assumes DIG/PHY coupling; `dcn314_dump_clk_registers` is a stub; DPM-table parsing assumes at least one valid FCLK and matching PMFW table sizes; register constants are locally hardcoded.
- Study notes: compare this file with `dcn315`/`dcn316` to see the family pattern; the most platform-specific logic is DPM-table-to-`clk_bw_params` translation and the low-power/Z-state sequencing.
