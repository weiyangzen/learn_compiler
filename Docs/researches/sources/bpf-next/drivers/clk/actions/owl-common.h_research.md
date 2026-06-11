# Research: sources/bpf-next/drivers/clk/actions/owl-common.h

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-common.h`
Shared OWL type definitions. `struct owl_clk_common` embeds `struct clk_hw` plus a `regmap`; `struct owl_clk_desc` groups clock arrays, onecell data, reset metadata, and the shared regmap for a SoC. Integration role is the object model that lets generic helpers operate on heterogeneous clock instances. Study note: `hw_to_owl_clk_common()` is the central cast used by every helper layer.
