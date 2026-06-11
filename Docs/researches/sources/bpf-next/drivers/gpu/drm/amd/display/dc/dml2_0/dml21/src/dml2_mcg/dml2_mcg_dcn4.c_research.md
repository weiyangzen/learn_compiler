# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn4.c

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn4.c`
- Purpose: builds minimum-clock tables (`dml2_mcg_min_clock_table`) for DCN4 from SoC clock tables and QoS/derate information.
- Important symbols: `mcg_dcn4_build_min_clock_table`, `build_min_clk_table_fine_grained`, `build_min_clk_table_coarse_grained`, `uclk_to_dram_bw_kbps`, `round_up_to_quantized_values`.
- Dependencies: reads `dml2_soc_bb`, especially `clk_table`, `dram_config`, downspread, and QoS derates.
- Integration role: feeds the core and DPMM layers with a normalized min-clock table that relates DRAM bandwidth states to required FCLK/DCFCLK.
- Risks/study notes: fine-grained mode synthesizes clock requirements and then prunes invalid/duplicate states; that transformation is nontrivial and worth tracing carefully. The file rejects SoCs with fewer than two DCFCLK/FCLK states. Declared `mcg_dcn4_unit_test` exists only in the header, not here.
