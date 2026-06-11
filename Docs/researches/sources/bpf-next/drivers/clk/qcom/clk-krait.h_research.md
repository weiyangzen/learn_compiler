# Research: sources/bpf-next/drivers/clk/qcom/clk-krait.h

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-krait.h`
- Defines Krait mux/divider clock structs and exported ops for drivers that work directly with `clk_hw` rather than `clk_regmap`.
- Important fields include mux parent maps, mirrored low-power-level (`lpl`) behavior, deferred reparenting state, erratum flagging, and the simple divider geometry.
- Study notes: several mux fields (`safe_sel`, `old_index`, `reparent`, `clk_nb`) are pure contract/state fields not enforced by helpers here, so higher-level Krait drivers carry the policy burden.
