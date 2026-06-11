# Research: sources/bpf-next/drivers/clk/qcom/clk-regmap-mux.h

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-mux.h`
- Declares the simple regmap mux wrapper used by the implementation above.
- Important fields are `reg`, `shift`, `width`, optional `parent_map`, and embedded `clk_regmap`.
- Study notes: because this wrapper has no handshake or cached state, it is best for passive selector fields rather than RCGR-like control blocks.
