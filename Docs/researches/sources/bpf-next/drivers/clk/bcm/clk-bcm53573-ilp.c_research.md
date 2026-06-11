# Research: sources/bpf-next/drivers/clk/bcm/clk-bcm53573-ilp.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-bcm53573-ilp.c`
Purpose: early ILP clock provider for BCM53573 that derives its rate by measuring a PMU ratio register against the parent clock. Important symbols: PMU register constants, `struct bcm53573_ilp`, `bcm53573_ilp_enable/disable/recalc_rate`, and `bcm53573_ilp_init()` registered through `CLK_OF_DECLARE`. Dependencies: parent syscon regmap from the node’s parent, OF parent clock name, and direct PMU measurement registers. Integration/risk/study notes: `recalc_rate` averages up to 20 changing samples and falls back if values stop changing, so accuracy depends on hardware responsiveness; this clock is needed very early, before full device model setup.
