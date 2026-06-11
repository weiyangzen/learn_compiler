# Research: sources/bpf-next/drivers/clk/uniphier/clk-uniphier-fixed-factor.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/uniphier/clk-uniphier-fixed-factor.c`
Purpose: UniPhier wrapper for devm-registered fixed-factor clocks. It allocates `struct clk_fixed_factor`, sets `CLK_SET_RATE_PARENT` only when a parent exists, and registers it. Integration role: used by the UniPhier static data arrays for the large number of derived PLL rates and divided bus clocks. Dependencies are only generic CCF and the local `uniphier_clk_fixed_factor_data` schema. Study note: unlike the TI fixed-factor path, this one is pure platform-driver/devm based and not OF-declared per-node.
