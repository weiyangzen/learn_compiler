# Research: sources/bpf-next/drivers/clk/at91/clk-plldiv.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-plldiv.c`
Purpose: Tiny helper implementing the `PLLADIV2` post-divider bit in `AT91_PMC_MCKR`. Important symbols are `struct clk_plldiv`, the `/1 or /2` logic in `clk_plldiv_recalc_rate()`, the nearest-of-two choice in `clk_plldiv_determine_rate()`, and `at91_clk_register_plldiv()`. Dependencies are `regmap`, common clock registration, and a single parent clock name. Integration role is to expose `plladivck` on SoCs where PLLA has a hardware divide-by-two stage before downstream consumers. Risks/study notes: the clock only supports two exact rates, and because it uses `MCKR`, its state is coupled to other master-clock-related register users.
