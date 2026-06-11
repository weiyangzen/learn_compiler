# Research: sources/bpf-next/drivers/clk/sunxi/clk-sun6i-apb0-gates.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-sun6i-apb0-gates.c`
Provides a data-driven APB0 gate clock driver for A31/A23 variants using a bitmask table (`struct gates_data`) matched from DT. The probe ioremaps one register block, fetches one parent clock, allocates a sparse `clk_onecell_data`, then registers one `clk_register_gate()` per set bit in the SoC mask and exposes them through `of_clk_add_provider()`. Study points: the mask controls ABI-visible clock indices; visible risk is weak DT validation, since `clock-output-names` reads are unchecked and gate registration failures are only `WARN_ON()`ed while the provider still gets registered.
