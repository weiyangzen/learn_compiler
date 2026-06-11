# Research: sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-dsidphy.c

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-dsidphy.c`
- Purpose: Innosilicon combo PHY driver supporting both MIPI D-PHY transmit mode and LVDS output mode, with a large amount of analog/digital timing and PLL programming.
- Important symbols/config: `struct inno_dsidphy` stores current `mode`, validated `dphy_cfg`, and an internal PLL model (`prediv`, `fbdiv`, `rate`). `inno_dsidphy_pll_calc_rate()` computes the best divider pair; `inno_dsidphy_mipi_mode_enable()` translates D-PHY timing options into register counters; `inno_dsidphy_lvds_mode_enable()` is a separate fixed-sequence path.
- Dependencies/integration: generic PHY with `.set_mode` and `.configure`, runtime PM, `ref` and `pclk` clocks, APB reset, and SoC-specific timing tables selected from the `of_match` data.
- Risks/study notes: the implementation is table- and formula-heavy, so unit mismatches matter. The `MAX_1_5GHZ` timing table entries appear to use small integer “MHz-like” rates while other tables use Hz, yet comparisons are against `pll.rate` in Hz; that inconsistency deserves scrutiny because it affects timing-row selection. `pclk_host` exists in the struct but is unused in the visible file.
