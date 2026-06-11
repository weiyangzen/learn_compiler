# Research: sources/bpf-next/drivers/power/supply/max77976_charger.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max77976_charger.c`
Purpose: compact I2C charger driver for MAX77976 with straightforward detection, minimal configuration, and a USB-type `power_supply`. `struct max77976` stores the client, regmap, and per-field handles; probe validates chip ID/version, unlocks protected registers, forces charger/buck mode, and then registers the power supply. Core helpers map `CHG_DTLS`, `BAT_DTLS`, `CHGIN_OK`, `CHG_CC`, and `CHGIN_ILIM` to kernel power-supply semantics, with writable current and input-current limits via `set_property()`. Integration is purely I2C/regmap/power-supply, with OF/I2C ID matching and no interrupt handling.

Risks/study notes: there is no runtime event/IRQ path, so user-visible state only updates when properties are polled. `max77976_set_integer()` simply clamps and divides, meaning non-exact user requests are rounded down silently to the nearest register step.
