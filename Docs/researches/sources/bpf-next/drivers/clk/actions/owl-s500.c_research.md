# Research: sources/bpf-next/drivers/clk/actions/owl-s500.c

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-s500.c`
Full clock/reset description for the Actions S500 CMU. It defines register offsets, per-PLL delays, parent-name arrays, factor/divider lookup tables, then statically instantiates dozens of PLL/mux/gate/divider/composite clocks, exports them through `s500_hw_clks`, defines reset lines in `s500_resets`, and registers both clock provider and reset controller in `s500_clk_probe()`. Dependencies are all OWL primitive headers plus dt-bindings for clock/reset IDs and `platform_device`. Risks/study notes: `owl_clk_regmap_init()` return value is dropped; several composites share the same gate/register resources; the file is the authoritative map from dt-binding IDs to hardware layout visible in this subset.
