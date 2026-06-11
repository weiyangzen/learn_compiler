# Research: sources/bpf-next/drivers/power/supply/twl6030_charger.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/twl6030_charger.c`
- Purpose/integration: USB charger driver for TWL6030/TWL6032; uses OF match data to distinguish extended current-range support, consumes battery info from the power-supply core, optionally measures `vusb` via IIO, and refreshes the charger watchdog periodically.
- Key points/risks: `twl6030_enable_usb()` rewrites multiple charger registers each time to defend against hardware resetting to conservative defaults, while `twl6030_config_cinlimit_reg()` encodes current-limit ranges differently for 6030 vs 6032. Validation around `constant_charge_voltage_max_uv/current_max_ua/charge_term_current_ua` is strict, but the voltage lower-bound check uses `350000` rather than `3500000`, which is notable when reviewing correctness.
