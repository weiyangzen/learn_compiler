# Research: sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dsi_pll.c

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dsi_pll.c`
Purpose: computes, enables, disables, reads back, and sanity-checks DSI PLLs for VLV/CHV and BXT/GLK. Important symbols are `dsi_clk_from_pclk()`, `dsi_calc_mnp()`, `vlv_dsi_pll_compute()/enable()/disable()`, `bxt_dsi_pll_compute()/enable()/disable()`, `bxt_dsi_pll_is_enabled()`, and the clock-divider helpers; dependencies include MMIO access, sideband CCK access, PLL register definitions, and `mipi_dsi_pixel_format_to_bpp()`. Integration role is to translate DSI link requirements into platform PLL state consumed by `vlv_dsi.c`; risks are heavy reliance on hardware-specific tables/constants (`lfsr_converts`, ratio ranges, divider encodings), hard-coded assumptions such as “no PLL sharing,” and hang avoidance logic around Broxton register access when dividers are invalid.
