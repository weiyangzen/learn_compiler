# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr.c`
Raven/DCN1 clock-manager implementation. Core logic is `rv1_update_clocks()`, which compares requested `dc_clocks` against cached state, coordinates RV SMU callbacks for `fclk`/`dcfclk`/deep-sleep limits, and calls `ramp_up_dispclk_with_dpp()` to sequence `dispclk`, `dppclk`, and `dprefclk` safely during bandwidth prepare/optimize transitions. Important details are the `safe_to_lower` gate, `rv1_determine_dppclk_threshold()`’s two-step thresholding around `max_supported_dppclk_khz`, and constructor setup of BIOS-derived `dentist_vco_freq_khz`, DFS-bypass capability, and spread-spectrum state; risk is high sequencing complexity and reliance on optional SMU hooks plus DPP divide-by-2 behavior staying aligned with hardware expectations.
