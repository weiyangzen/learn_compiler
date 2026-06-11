# Research: sources/bpf-next/drivers/input/touchscreen/tsc2007_core.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/tsc2007_core.c`
- Purpose: full I2C/input driver for TSC2007 controllers, supporting threaded IRQ sampling, optional polling between pen-down checks, optional platform data, and optional IIO side integration.
- Important symbols/config: `tsc2007_xfer()` decodes the controller’s byte-swapped 12-bit read format; `tsc2007_soft_irq()` loops while pen is down, reads X/Y/Z1/Z2 under `mlock`, computes resistance with `tsc2007_calculate_resistance()`, and reports `BTN_TOUCH`/`ABS_PRESSURE`; DT/device properties include `ti,max-rt`, `ti,fuzzx`, `ti,fuzzy`, `ti,fuzzz`, `ti,poll-period`, and required `ti,x-plate-ohms`.
- Dependencies: `i2c_smbus_read_word_data()`, input/touchscreen helpers, optional GPIO pendown input, optional `platform_data/tsc2007.h`, and optional `tsc2007_iio.c`.
- Integration role: creates the input device, requests the threaded IRQ if present, powers down the ADC into PENIRQ mode on open/probe, and optionally registers IIO channels after input registration.
- Risks/study notes: if there is no pendown callback, pen-up fallback relies on pressure going to zero; pressure is inverted to `max_rt - rt` before reporting; hardware init/exit hooks from platform data are supported but entirely board-defined.
