# Research: sources/bpf-next/drivers/clk/at91/clk-slow.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-slow.c`
Purpose: Read-only slow-clock selector for AT91SAM9260-style hardware. Important symbols are `struct clk_sam9260_slow`, `clk_sam9260_slow_get_parent()`, and `at91_clk_register_sam9260_slow()`, which reads `AT91_PMC_SR.AT91_PMC_OSCSEL`. Dependencies are just `regmap`, common clock registration, and exactly two parent names from DT glue. Integration role is to expose the currently selected slow-clock source into the clock framework for older platforms. Risks/study notes: there is no parent switching support here, only observation, so DT must accurately describe both possible parents.
