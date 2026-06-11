# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_pll.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_pll.c`
- Purpose: HDMI-specific PLL front-end: clock computation, DSS PLL registration, power callbacks, and resource initialization for the HDMI PLL block.
- Important symbols: `hdmi_pll_compute()`, `hdmi_pll_init()/uninit()`, local enable/disable callbacks, and hardware capability tables `dss_omap4_hdmi_pll_hw` / `dss_omap5_hdmi_pll_hw`.
- Dependencies: generic DSS PLL framework from `pll.c`, DSS control helpers, WP power control, and `sys_clk`.
- Integration role: converts requested TMDS clock into `dss_pll_clock_info`, then exposes the HDMI PLL as a generic `struct dss_pll` instance used by `hdmi5.c`.
- Risks: naming is slightly inconsistent (`dsi_pll_ops`, `dsi_init_pll_data` in HDMI code); computation uses integer/fractional approximation and assumes one output divider `m2`; no explicit bounds check beyond underlying HW tables.
- Study notes: OMAP5 path supports fractional `mf` and different `clkdco` limits; `sd` sigma-delta setting is derived from `fint * m / 250MHz`.
