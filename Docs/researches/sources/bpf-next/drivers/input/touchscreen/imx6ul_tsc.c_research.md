# Research: sources/bpf-next/drivers/input/touchscreen/imx6ul_tsc.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/imx6ul_tsc.c`
- Purpose: platform driver for the i.MX6UL on-chip touchscreen controller plus its ADC backend.
- Important symbols: ADC init/calibration in `imx6ul_adc_init()`, hardware workaround `imx6ul_tsc_channel_config()`, TSC setup/start/stop, TSC IRQ measurement path, and ADC completion IRQ for calibration.
- Dependencies/integration: platform resources expose separate TSC/ADC register blocks and IRQs; uses clocks, one `xnur` GPIO, DT properties for timing/averaging/debounce, and input open/close to gate hardware.
- Risks/study notes: driver is heavily timing- and register-sequence-dependent; there is an explicit hardware channel-remap workaround; debounce-delay handling converts time to coarse hardware encodings, so property precision is limited.
