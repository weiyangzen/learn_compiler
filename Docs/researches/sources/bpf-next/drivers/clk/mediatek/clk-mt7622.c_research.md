# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7622.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622.c`
- Purpose: Main MT7622 topckgen/pericfg driver defining most muxes, fixed roots, factors, adjustable dividers, top gates, peri gates, and one peribus mux.
- Important symbols/config: Large sets `top_fixed_clks`, `top_divs`, `top_clks`, `top_adj_divs`, `peri_clks`, `top_muxes`, `peri_muxes`; descriptors `topck_desc` and `peri_desc` share `mt7622_clk_lock` and the peripheral descriptor also carries a reset description.
- Dependencies/integration: Served by `mtk_clk_simple_probe` on `"mediatek,mt7622-topckgen"` and `"mediatek,mt7622-pericfg"`. Depends on earlier PLL provider from `clk-mt7622-apmixedsys.c`.
- Risks: A few muxes use surprising parent arrays (`CLK_TOP_MSDC50_0_SEL` uses `uart_parents` in the visible code), which could be intentional reuse or a bug; worth cross-checking if behavior matters. Many clocks are modeled as factors over other generated names, so naming consistency is critical.
- Study notes: This file is the central frequency-plan definition for MT7622; the other MT7622 domain files mostly only gate or mux these outputs.
