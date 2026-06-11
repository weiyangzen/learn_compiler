# Research: sources/bpf-next/drivers/iio/adc/rzn1-adc.c

Source group: `group-001935-28a9461edaa5`
Grouped report: `Docs/researches/groups/group-001935-28a9461edaa5_research.md`

## `sources/bpf-next/drivers/iio/adc/rzn1-adc.c`
- Purpose: Renesas RZ/N1 ADC controller driver that can expose ADC1 channels, ADC2 channels, or both, depending on which regulator pairs are described/enabled in DT.
- Important symbols/config: three static channel tables model ADC1-only, ADC2-only, and mixed-core cases; mixed mode switches scale from shared-by-type to per-channel because Vref may differ between cores. `rzn1_adc_core_get_regulators()` uses optional regulator presence as the feature gate for each ADC core.
- Dependencies/integration: MMIO platform driver with enabled `pclk` and `adc` clocks, runtime PM, regulators `adc{1,2}-avdd` and `adc{1,2}-vref`, and IIO direct mode.
- Risks: `rzn1_adc_read_raw_ch()` assigns `ret = IIO_VAL_INT` but returns `0`, so successful raw conversions likely report the wrong IIO return code. Channel numbering is logical 0..15, while hardware VC routing allows future cross-core pairings not yet represented in IIO channels.
- Study notes: conversion uses VC slots as transient routing state: one IIO channel maps to one VC programmed on demand, not to a permanently assigned hardware sequence entry.
