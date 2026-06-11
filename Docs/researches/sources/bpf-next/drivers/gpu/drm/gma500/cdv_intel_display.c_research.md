# Research: sources/bpf-next/drivers/gpu/drm/gma500/cdv_intel_display.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/cdv_intel_display.c`
Purpose: Cedarview CRTC/display engine logic, especially PLL search/programming, DPIO sideband access, modeset programming, and watermark/self-refresh handling. Important symbols: `cdv_intel_limits[]`, sideband helpers `cdv_sb_read/write/reset`, `cdv_dpll_set_clock_cdv`, `cdv_intel_limit/clock/find_dp_pll`, `cdv_update_wm`, `cdv_intel_crtc_mode_set`, `cdv_intel_crtc_mode_get`, and exported helper/clock func tables. Dependencies/integration: used by the chip ops as the CRTC helper backend, and by DP code for M/N programming. Risks/study notes: heavy dependence on magic DPIO values and output-type inspection; `cdv_intel_crtc_mode_set()` mixes connector scan, refclk selection, PLL programming, LVDS special cases, and register writes in one long path, so error handling and hardware sequencing are central review points.
