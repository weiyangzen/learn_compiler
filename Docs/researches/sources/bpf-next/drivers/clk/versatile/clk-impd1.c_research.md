# Research: sources/bpf-next/drivers/clk/versatile/clk-impd1.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/versatile/clk-impd1.c`
Platform driver for the ARM Integrator/IM-PD1 system controller’s two VCOs. It defines two `icst_params`/`clk_icst_desc` pairs, resolves the parent syscon regmap, detects child compatibles `"arm,impd1-vco1"` and `"arm,impd1-vco2"`, and registers each as an ICST clock provider. Dependencies are `syscon_node_to_regmap()`, ICST helpers, and child DT enumeration in `integrator_impd1_clk_probe()`. Study note: this file is mostly binding/assembly glue; failures are localized per child and stop probing.
