# Research: sources/bpf-next/drivers/clk/at91/clk-smd.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-smd.c`
Purpose: Implements the SAM9X5 SMD clock as a parent mux plus integer divider over `AT91_PMC_SMD`. Important symbols are `SMD_DIV_SHIFT`, `SMD_MAX_DIV`, the recalc/determine/set parent and set rate helpers, and `at91sam9x5_clk_register_smd()`. Dependencies are `regmap`, common clock mux/rate APIs, and callers that provide one or two parents. Integration role is specific to SoCs exposing the SMD domain and is used in the SAM9X5 family setup. Risks/study notes: only exact integer divisors from 1 to 16 are accepted by `set_rate()`, and the implementation is unlocked despite shared register access.
