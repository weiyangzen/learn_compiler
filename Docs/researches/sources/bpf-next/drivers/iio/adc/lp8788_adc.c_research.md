# Research: sources/bpf-next/drivers/iio/adc/lp8788_adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/lp8788_adc.c`
- Purpose: TI LP8788 MFD ADC driver exposing multiple PMIC internal/external voltage/current/temp channels with fixed per-channel scale factors.
- Key symbols/config: `lp8788_scale[]` holds per-channel micro-unit scaling constants; `lp8788_get_adc_result()` writes `LP8788_ADC_CONF`, polls `LP8788_ADC_DONE` up to five times, then assembles a 12-bit result from two raw bytes.
- Integration/deps: uses LP8788 MFD byte/multibyte accessors, optional platform-provided IIO maps or built-in charger maps, and registers as a direct-mode platform IIO device.
- Risks/study notes: conversion-done polling does not explicitly error if retries expire but the final raw read still occurs; scales are fixed constants with no regulator-based adjustment; channel set comes from `enum lp8788_adc_id` in the MFD headers, so ABI depends on that external definition.
