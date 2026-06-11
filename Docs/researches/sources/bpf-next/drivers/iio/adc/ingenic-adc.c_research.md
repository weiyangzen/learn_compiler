# Research: sources/bpf-next/drivers/iio/adc/ingenic-adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/ingenic-adc.c`
- Purpose: multi-SoC Ingenic JZ47xx ADC driver covering AUX, battery, and touchscreen capture/buffered modes with SoC-specific clock/divider and scale metadata.
- Key symbols/config: `ingenic_adc_soc_data` selects per-SoC channel tables, battery scaling tables, AUX mode availability, and clock-divider init; direct reads go through `ingenic_adc_capture()` which temporarily disables `CMD_SEL`; touchscreen buffered mode uses `ADCMD` programming generated from active scan mask pairs.
- Integration/deps: uses DT compatible data, platform IRQ/MMIO, prepared `adc` clock, fwnode translation for consumer args, and IIO software buffer mode for touch scans.
- Risks/study notes: AUX direct reads are serialized separately with `aux_lock` because AUX channel select is shared state; battery scale may be writable only on SoCs with `battery_vref_mode`; buffer path pushes raw `ADTCH` words and assumes scan mask layout in 2-bit pairs, so channel ordering is hardware-specific and worth tracing carefully.
