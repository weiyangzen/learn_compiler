# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8173-vencsys.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8173-vencsys.c`
Purpose: registers MT8173 video encoder and “venclt” gate clocks from a shared driver. Important symbols/config: one gate bank with inverted set/clear ops defines `venc_clks[]` and `venclt_clks[]`; `of_match_clk_mt8173_vencsys` selects either `venc_desc` or `venc_lt_desc` based on compatible `mt8173-vencsys` vs `mt8173-vencltsys`. Dependencies/integration: simple-probe driver that depends on `mm_sel`, `venc_sel`, and `venclt_sel` parents from topckgen. Risks/study notes: same MMIO layout is reused for two different IP blocks, so compatible matching is what determines the exported clock ID set.
