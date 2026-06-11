# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7988-topckgen.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7988-topckgen.c`
Purpose: declares the MT7988 top clock generator and MCUSYS clock topology as `mtk_clk_desc` data consumed by `mtk_clk_simple_probe`. Important symbols/config: `top_fixed_clks` seeds `top_xtal`; `top_divs` derives many PLL fractions; `top_muxes` maps `CLK_CFG_0..18` register fields with `MUX_GATE_CLR_SET_UPD(_FLAGS)` and marks bus-critical paths like `axi_infra_sel`, `sysaxi_sel`, `sysapb_sel`, `dramc_sel`; `top_aud_divs` adds `aud_i2s_m`; `mcu_muxes` exposes `mcu_bus_div_sel` and `mcu_arm_div_sel`; `of_match_clk_mt7988_topckgen` switches between `topck_desc` and `mcusys_desc`. Dependencies/integration: relies on MediaTek common clock helpers plus DT IDs from `mediatek,mt7988-clk.h`; parent names such as `mpll`, `mmpll`, `sgmpll`, `wedmcupll`, `arm_b`, `ccipll2_b` must be provided by other clock drivers. Risks/study notes: this file is almost entirely string-linked topology, so parent-name mismatches are the main failure mode; critical flags indicate clocks Linux must not accidentally gate or reparent.
