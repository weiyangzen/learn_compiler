# Research: sources/bpf-next/drivers/clk/at91/at91sam9n12.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/at91sam9n12.c`
Purpose: PMC setup for AT91SAM9N12, notable for adding an internal RC main oscillator and a separate `pllbck` path used for USB. Key configuration includes `mck_characteristics.have_div3_pres = 1`, `plla_characteristics`, `pllb_characteristics`, `at91sam9n12_pcr_layout`, and the system/peripheral clock tables consumed by `at91sam9n12_pmc_setup()`. Dependencies are the shared main/master/peripheral/usb helpers, PCR-based peripheral control via `pmc_pcr_lock`, and DT parents `slow_clk`/`main_xtal`. Integration role is to assemble a family-specific provider where peripheral clocks are registered through `at91_clk_register_sam9x5_peripheral()` instead of legacy PCER bits. Risks/study notes: the design depends on exact PCR layout semantics and hardcoded parent order, and the error path again only frees `pmc_data`.
