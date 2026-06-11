# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/pll.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/pll.c`
- Purpose: generic DSS PLL framework: registry, enable/disable lifecycle, configuration commit helpers, and search utilities for divider calculation.
- Important symbols: `dss_pll_register()/unregister()/find()`, `dss_pll_enable()/disable()/set_config()`, `dss_pll_calc()`, `dss_pll_hsdiv_calc()`, `dss_pll_write_config_type_a()/type_b()`, `dss_pll_wait_reset_done()`.
- Dependencies: Linux clocks, optional regulators, sleep/jiffies timing, low-level register access.
- Integration role: common backend for HDMI PLL and video PLL implementations; SoC-specific front-ends provide `struct dss_pll_hw` and power callbacks, this file handles standard programming flows.
- Risks: global registry is fixed-size (`dss_plls[4]`); several waits are polling loops with hardcoded budgets; config writers assume caller-supplied `cinfo` fits HW tables.
- Study notes: type A and type B writers target different PLL register layouts; type B includes fractional `mf` and `sd` programming, which HDMI OMAP5 uses.
