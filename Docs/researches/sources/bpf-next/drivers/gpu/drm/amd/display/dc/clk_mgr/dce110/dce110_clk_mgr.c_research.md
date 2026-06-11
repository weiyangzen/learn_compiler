# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce110/dce110_clk_mgr.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce110/dce110_clk_mgr.c`
DCE110 specialization over the shared DCE base. Key additions are `dce110_fill_display_configs()`, `dce11_pplib_apply_display_requirements()`, a DCE110-specific max-clock table, and `dce11_update_clocks()` which applies a 15% display-clock patch when DFS bypass is inactive before requesting pplib power levels and reprogramming dispclk. Visible risks: `line_time_in_us` is derived from `context->streams[0]` rather than the chosen stream when updating `crtc_index`, and `clk_mgr_base->clks.dispclk_khz` is set to the patched request rather than the actual returned clock value.
