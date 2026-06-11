# Research: sources/bpf-next/drivers/input/touchscreen/novatek-nvt-ts.c

Source group: `group-002035-f7e73b7adfaf`
Grouped report: `Docs/researches/groups/group-002035-f7e73b7adfaf_research.md`

## `sources/bpf-next/drivers/input/touchscreen/novatek-nvt-ts.c`
Purpose: lean I2C multitouch driver for Novatek NT11205/NT36672A-class controllers, discovered by reading a parameter block after power-up. Important symbols/config: `nvt_ts_read_data()` performs register+read transactions; `nvt_ts_probe()` powers regulators, deasserts reset long enough to read dimensions/max touches/IRQ type/chip ID, then reasserts reset until the input device is opened; `nvt_ts_irq()` decodes 6-byte touch records with slot ID and new/update/release states. Dependencies/integration: `vcc`/`iovcc` regulators, reset GPIO, dynamic IRQ trigger selection from device parameters, MT slots with touchscreen properties, and open/close-driven power. Risks/study notes: parameter validation is strict and rejects unknown controllers entirely; each touch record always reports coordinates even on release paths; runtime behavior assumes the device is kept in reset while closed, so wake/latency characteristics come from `open()`.
