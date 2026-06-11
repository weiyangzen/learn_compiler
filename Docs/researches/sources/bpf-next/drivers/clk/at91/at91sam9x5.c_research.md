# Research: sources/bpf-next/drivers/clk/at91/at91sam9x5.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/at91sam9x5.c`
Purpose: Shared PMC constructor for the AT91SAM9x5 family and its variants (`g15`, `g25`, `g35`, `x25`, `x35`). Key symbols are the common `at91sam9x5_pmc_setup()` helper, variant-specific extra peripheral tables terminated by `.id == 0`, optional `lcdck` injection through `has_lcdck`, and the PCR layout used for peripherals. Dependencies include RC/main oscillator helpers, classic PLLA plus `plladivck`, UTMI/USB/SMD clock helpers, and DT-compatible wrappers registered through multiple `CLK_OF_DECLARE` entries. Integration role is to centralize most clock tree construction while allowing small SKU-specific deltas in extra peripherals and presence of `lcdck`. Risks/study notes: the design relies on sentinel-terminated extra peripheral tables and hardcoded parent ordering, and a failed late registration leaves previously registered clocks intact.
