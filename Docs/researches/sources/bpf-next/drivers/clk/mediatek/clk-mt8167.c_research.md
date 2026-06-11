# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8167.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8167.c`
Purpose: the main MT8167 clock topology file, combining fixed clocks, fixed factors, top muxes/dividers/gates, and a small infracfg mux block. Important symbols/config: `fixed_clks` introduces placeholders and board-rate constants (`mempll`, DSI, LVDS, etc.); `top_divs` expands PLL outputs heavily; `top_muxes` program multiple `CLK_MUX_SEL*` words; `ifr_muxes` define infra sub-muxes; `top_adj_divs` create audio divider stages; `top_clks` provides many gate stages including APLL enable gates and secondary generated roots; `of_match_clk_mt8167` exposes separate `topck_desc` and `infra_desc`. Dependencies/integration: depends on PLL names from the MT8167 apmixed driver and on the common MediaTek mux/gate/divider framework. Risks/study notes: many parent arrays contain `clk_null` placeholders, so not every selection is meaningful; the module description contains a cosmetic encoding typo (`MTì8167`), and topology tracing often needs both mux and gate layers because many parents are intermediate generated clocks (`rg_*`, `apll12_div*`).
