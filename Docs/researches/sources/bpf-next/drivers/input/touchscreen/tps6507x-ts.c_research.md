# Research: sources/bpf-next/drivers/input/touchscreen/tps6507x-ts.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/tps6507x-ts.c`
- Purpose: touchscreen driver layered on the TPS6507x PMIC ADC/TSC block, implemented as a polled input device.
- Key symbols/config: `tps6507x_adc_conversion()` programs `TSCMODE`, starts conversion, polls `ADCONFIG`, and reconstructs 10-bit values from result registers; `tps6507x_ts_poll()` uses pressure thresholding, then reads X and Y if pressed.
- Dependencies/integration: MFD callbacks `read_dev`/`write_dev`, optional board/platform `touchscreen_init_data`, polled input API, BUS_I2C identity despite being a PMIC subdevice.
- Risks/study notes: interrupt behavior depends on always returning the ADC/TSC block to standby via `tps6507x_adc_standby()`; pressure threshold is static (`min_pressure`) and board-tuned; busy-wait conversion polling is simple but synchronous.
