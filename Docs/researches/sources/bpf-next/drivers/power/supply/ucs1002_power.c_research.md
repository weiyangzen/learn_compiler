# Research: sources/bpf-next/drivers/power/supply/ucs1002_power.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/ucs1002_power.c`
- Purpose/integration: I2C/regmap driver for Microchip UCS1002 exposing a USB power-supply plus a fixed 5 V regulator; supports current measurement, accumulated charge, current limit control, USB charging-mode selection, presence, and health IRQs.
- Key points/risks: power-supply writes map `CURRENT_MAX` to ILIMIT register values and `USB_TYPE` to switch active-mode bits; `health_poll` interprets alert status into `POWER_SUPPLY_HEALTH_*` and notifies sysfs. Study the interaction between `output_disable`, regulator enable/disable wrappers, and `set_max_current(0)`: regulator state can intentionally diverge from consumer enable requests until a nonzero budget is restored.
