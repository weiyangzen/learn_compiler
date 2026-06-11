# Research: sources/bpf-next/drivers/clk/at91/clk-peripheral.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-peripheral.c`
Purpose: Provides both legacy PCER/PCDR-based peripheral clocks and newer PCR/divider-based SAM9X5+ peripheral clocks. Important symbols are `pmc_pcr_lock`, `struct clk_peripheral`, `struct clk_sam9x5_peripheral`, the `auto_div` logic, `clk_sam9x5_peripheral_determine_rate()`, and the two exported registration helpers. Dependencies are `regmap`, PMC PCR layout definitions, common clock range requests, and SoC-specific parent/range selection. Integration role is broad: almost all PMC setup files build their peripheral inventories through one of these APIs. Risks/study notes: `id < 2` is treated as always-enabled and bypasses normal control, and auto-divider selection only derives from parent 0 and max range, so parent changes or unusual ranges can make state reasoning subtle.
