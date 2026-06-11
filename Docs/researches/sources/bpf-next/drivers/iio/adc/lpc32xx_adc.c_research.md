# Research: sources/bpf-next/drivers/iio/adc/lpc32xx_adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/lpc32xx_adc.c`
- Purpose: LPC32xx 3-channel ADC driver using completion/IRQ-based single conversions and optional scale support if a `vref` regulator exists.
- Key symbols/config: conversion sequence writes constant-required bits into `SELECT`, triggers with `PDN_CTRL|STROBE`, and waits for ISR to read `VALUE`; two channel tables exist so scale attributes are only exposed when `vref` is present.
- Integration/deps: uses platform MMIO/IRQ, a plain clock gate enabled only during conversion, optional `"vref"` regulator, and OF compatible `"nxp,lpc3220-adc"`.
- Risks/study notes: raw path uses `wait_for_completion()` with no timeout, so missed IRQs can hang callers; probe chooses between scale/no-scale channel arrays at runtime, which is an ABI-visible difference based on regulator presence.
