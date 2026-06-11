# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_clock_source.c

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_clock_source.c`
- Purpose: pixel clock generation logic across DCE/DCN generations: PLL divider calculation, ATOMBIOS adjustment, spread-spectrum handling, HDMI deep-color resync, DP DTO programming, and per-generation constructor/function-table selection.
- Important symbols/config: `calculate_fb_and_fractional_fb_divider`, `calculate_pixel_clock_pll_dividers`, `pll_adjust_pix_clk`, `enable_spread_spectrum`, `dce110_program_pix_clk`, `dcn3*_program_pix_clk`, `video_optimized_pixel_rates`, `look_up_in_video_optimized_rate_tlb`; depends on ATOMBIOS callbacks, `clk_mgr`, `dccg`, `fixed31_32`, and `clock_source_funcs`.
- Integration role / risks / study notes: this is the bridge from mode timing requests to hardware/BIOS clock programming; key study areas are the DCE PLL path versus later DP_DTO-only paths. Visible risk: `calculate_pixel_clock_pll_dividers` initializes `err_tolerance` to `MAX_PLL_CALC_ERROR` despite comments claiming it starts minimal, so tolerance search/readability deserves scrutiny.
