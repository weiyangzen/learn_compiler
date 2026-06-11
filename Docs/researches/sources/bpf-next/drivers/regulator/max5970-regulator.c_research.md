# Research: sources/bpf-next/drivers/regulator/max5970-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max5970-regulator.c`
- Purpose: platform-side regulator and monitoring driver for MAX5970/MAX5978 hot-swap switches, combining regulator controls, hwmon telemetry, and IRQ-based fault reporting.
- Important symbols/config: `struct max5970_regulator` stores ADC/current-range calibration and shunt value; `max5970_read_adc()` decodes 10-bit ADC pairs; regulator ops add UVP/OVP/OCP programming via `max597x_set_uvp/ovp/ocp`; hwmon visibility depends on per-channel shunt data from DT property `shunt-resistor-micro-ohms`.
- Dependencies/integration: depends on parent MFD regmap/macros from `<linux/mfd/max5970.h>`, registers two `sw*` regulators, optionally a hwmon device, and a `devm_regulator_irq_helper()` notifier path that maps FAULT0/1/2 plus STATUS0 into regulator events/errors.
- Risks/study notes: `data` passed into IRQ setup is the last allocated per-channel struct, but IRQ logic assumes shared device-level data (`num_switches`, `regmap`), so it works only because those fields are duplicated; fault registers are read-and-cleared, so consumers must react promptly; OCP disable is emulated by programming max threshold, not a true hardware off switch.
