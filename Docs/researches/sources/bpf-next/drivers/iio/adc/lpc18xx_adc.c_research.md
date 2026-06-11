# Research: sources/bpf-next/drivers/iio/adc/lpc18xx_adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/lpc18xx_adc.c`
- Purpose: simple polling-only ADC driver for LPC18xx, intentionally omitting interrupts, DMA, burst mode, and hardware triggers.
- Key symbols/config: cached `cr_reg` stores computed clock divider and power-up bit; `lpc18xx_adc_read_chan()` writes selected channel plus `START_NOW`, then polls `GDR` for `CONV_DONE` and extracts a 10-bit sample.
- Integration/deps: uses enabled input clock, `vref` regulator, platform MMIO, OF compatible `"nxp,lpc1850-adc"`, and devm cleanup helpers to clear the control register and disable the regulator.
- Risks/study notes: timeout window is very short (`3..9` us poll parameters), so clock/divider assumptions are important; no runtime PM or interrupt path exists; scale is tied to regulator voltage read at access time.
