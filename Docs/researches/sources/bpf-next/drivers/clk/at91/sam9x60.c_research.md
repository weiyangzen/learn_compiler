# Research: sources/bpf-next/drivers/clk/at91/sam9x60.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/sam9x60.c`
Purpose: Monolithic PMC setup for SAM9X60 using the newer fractional/divider PLL framework, programmable clocks, system/peripheral clocks, and generated clocks. Important symbols are the SoC-specific master/PLL/program/pcr layouts, `plla_characteristics`/`upll_characteristics`, the `sam9x60_systemck[]`, `sam9x60_periphck[]`, and `sam9x60_gck[]` inventories, and `sam9x60_pmc_setup()`. Dependencies are `sam9x60_clk_register_frac_pll()`, `sam9x60_clk_register_div_pll()`, generic master/peripheral/generated/programmable helpers, `regmap`, and DT parents `td_slck`, `md_slck`, `main_xtal`. Integration role is to register a full indexed PMC provider where `pllack_divck` and `upllck_divck` feed master, USB, programmable, peripheral, and generated clock domains. Risks/study notes: many relationships are encoded purely by string parent names and numeric PMC IDs, so binding/index drift would be hard to detect early; late failure again only frees `pmc_data`.
