# Research: sources/bpf-next/drivers/clk/x86/clk-lgm.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/x86/clk-lgm.c`
Lightning Mountain top-level clock topology. It declares divider tables, parent sets, PLL descriptors, branch descriptors, and ddiv descriptors covering CPU, interconnect, storage, peripheral, and gate clocks, then `lgm_cgu_probe()` allocates a provider, gets the syscon regmap, registers PLLs, branches, DDIV clocks, and publishes them through `devm_of_clk_add_hw_provider()`. Study note: this file is the SoC clock manifest; semantic meaning is concentrated in static arrays rather than imperative code.
