# Research: sources/bpf-next/drivers/clk/at91/at91sam9g45.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/at91sam9g45.c`
Purpose: SoC-specific PMC clock tree bring-up for AT91SAM9G45. Important symbols are `mck_characteristics`, `plla_characteristics`, the `at91sam9g45_systemck[]`/`at91sam9g45_periphck[]` inventories, and `at91sam9g45_pmc_setup()`, which wires `main_osc -> mainck -> pllack -> plladivck/utmick -> masterck_* -> system/peripheral/program clocks`. Dependencies are the common `pmc.h` registration helpers, `regmap`, DT `clock-names` entries `slow_clk` and `main_xtal`, and `dt-bindings/clock/at91.h` indices. Integration role is early boot registration via `CLK_OF_DECLARE`, with `ddrck` marked critical and two programmable clocks exported through `of_clk_add_hw_provider()`. Risks/study notes: IDs and parent names are hardcoded, and failure cleanup only frees `pmc_data`, not any earlier successful clock registrations.
