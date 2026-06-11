# Research: sources/bpf-next/drivers/iio/adc/imx7d_adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/imx7d_adc.c`
- Purpose: Freescale i.MX7D ADC driver using IRQ/completion-based single conversions and reporting sample frequency derived from internal timing configuration.
- Key symbols/config: `imx7d_adc_feature` holds pre-divider, averaging count, and `core_time_unit`; `imx7d_adc_channel_set()` maps requested logical channel to one of four hardware channels A-D; scale uses `vref` regulator and fixed 12-bit resolution.
- Integration/deps: uses platform MMIO/IRQ, clock `"adc"`, regulator `"vref"`, OF compatible `"fsl,imx7d-adc"`, debugfs register access, and simple suspend/resume hooks that fully disable/enable hardware.
- Risks/study notes: `read_raw()` masks `chan->channel` with `0x03`, so exposed channels 4-15 alias onto hardware channels 0-3 in this source view; timeout handling is basic and does not reinitialize hardware; power management uses device-managed cleanup plus PM ops, so ordering matters if modified.
