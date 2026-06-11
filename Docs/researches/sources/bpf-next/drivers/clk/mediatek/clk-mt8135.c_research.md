# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8135.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8135.c`
Purpose: defines MT8135 topckgen, infracfg, and pericfg clocks, including derived PLL factors, top muxes, gates, UART sub-muxes, and reset-controller metadata. Important symbols/config: `top_divs` creates a large derived-rate namespace from PLL outputs and several dummy/fixed-rate placeholders; `top_muxes` map `CLK_CFG_*` register fields; `infra_clks` and `peri_gates` encode gate bits for infra/peripheral domains; `peri_clks` provides per-UART source muxes; `clk_rst_desc[]` describes simple reset banks; `of_match_clk_mt8135` selects `infra_desc`, `peri_desc`, or `topck_desc` by compatible. Dependencies/integration: uses `mtk_clk_simple_probe/remove`, common gate/pll helpers, and DT clock IDs from `mt8135-clk.h`; it consumes PLL names exported by the MT8135 apmixed driver. Risks/study notes: many dummy or `clk_null`-backed clocks mean some outputs are placeholders rather than measurable frequencies; parent strings like `msdc30_4_sel` feeding `CLK_PERI_MSDC30_3` need cross-checking during topology review.
