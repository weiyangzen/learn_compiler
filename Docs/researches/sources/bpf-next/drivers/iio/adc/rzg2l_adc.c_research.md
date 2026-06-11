# Research: sources/bpf-next/drivers/iio/adc/rzg2l_adc.c

Source group: `group-001935-28a9461edaa5`
Grouped report: `Docs/researches/groups/group-001935-28a9461edaa5_research.md`

## `sources/bpf-next/drivers/iio/adc/rzg2l_adc.c`
- Purpose: Renesas RZ/G2L/RZ/G3S platform ADC driver for direct single-conversion reads with interrupt completion and runtime PM.
- Important symbols/config: `rzg2l_adc_hw_params` captures SoC-specific masks, sampling defaults, interrupt width, channel count, and optional `ADIVC` divider support. `rzg2l_adc_parse_properties()` builds the channel table from DT child nodes using the generic IIO ADC helper.
- Dependencies/integration: MMIO + platform IRQ + reset controls (`adrst-n`, `presetn`) + runtime PM. Conversion path is serialized with `adc->lock`, programs a one-hot channel mask into `ADM2`, waits on `completion`, then reads `ADCR(n)`.
- Risks: direct-read only; no scale/offset ABI is exported, so consumers get raw codes only. `RZG2L_ADC_TIMEOUT` is derived from `usecs_to_jiffies(4)`, so effective timeout granularity depends on kernel tick resolution and is easy to misread as a strict 4 us bound.
- Study notes: channel type is data-driven from `rzg2l_adc_channels[]`; channel 8 on RZ/G3S is `IIO_TEMP`, which changes only the exported label/type, not the raw conversion path.
