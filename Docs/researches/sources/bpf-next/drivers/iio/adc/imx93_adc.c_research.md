# Research: sources/bpf-next/drivers/iio/adc/imx93_adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/imx93_adc.c`
- Purpose: NXP i.MX93 ADC driver with explicit calibration, runtime PM, one-shot normal conversions, and IRQ/completion signaling.
- Key symbols/config: power control via `IMX93_ADC_MCR`, calibration flow in `imx93_adc_calibration()`, channel masking in `IMX93_ADC_NCMR0`, and result fetch from `PCDRn`; scale uses `vref`, sample frequency uses `ipg_clk`.
- Integration/deps: requires the third platform IRQ (`platform_get_irq(..., 2)`), `ipg` clock, `vref` regulator, OF compatible `"nxp,imx93-adc"`, and runtime PM autosuspend.
- Risks/study notes: calibration can block up to 2 minutes in probe; `pm_runtime_get_sync()` errors are not checked in reads; IRQ handler treats unexpected bits as `IRQ_NONE` after clearing/logging, which can complicate shared-interrupt diagnosis.
