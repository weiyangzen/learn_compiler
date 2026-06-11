# Research: sources/bpf-next/drivers/clk/clk-lochnagar.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-lochnagar.c`
- Purpose: board-level clock routing for Cirrus Lochnagar 1/2, mainly enable bits plus parent selection among many board clocks.
- Key symbols: `lochnagar1_clk_parents[]` / `lochnagar2_clk_parents[]`, descriptor tables `lochnagar*_clks[]`, and `lochnagar_clk_ops` implementing prepare/unprepare plus muxing.
- Integration: platform driver obtains regmap from the parent MFD, registers only the clocks present in the chosen board config, and exports clocks by DT index.
- Risks/study notes: no rate calculation or gating status ops exist, so this is strictly a control-plane mux/enable layer; invalid parent reads return `clk_hw_get_num_parents(hw)` as a sentinel-style error.
