# Research: sources/bpf-next/drivers/clk/qcom/clk-regmap-phy-mux.h

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-phy-mux.h`
- Documents and declares the PHY mux wrapper used to integrate PHY pipe/symbol clock parking into normal clock enable sequencing.
- Important symbol is `struct clk_regmap_phy_mux { u32 reg; struct clk_regmap clkr; }`.
- Study notes: the long comment is the real contract here: “disabled” means switched to a safe reference source so that PHY/GDSC orderings remain valid.
