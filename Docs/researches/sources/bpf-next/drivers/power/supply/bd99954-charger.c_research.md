# Research: sources/bpf-next/drivers/power/supply/bd99954-charger.c

Source group: `group-003102-7b587416f1f9`
Grouped report: `Docs/researches/groups/group-003102-7b587416f1f9_research.md`

## `sources/bpf-next/drivers/power/supply/bd99954-charger.c`
- Purpose: I2C/regmap charger driver for the ROHM BD99954, exposing charger status plus battery telemetry accessed through the charger IC.
- Important symbols/configuration: `struct bd9995x_device` owns the I2C client, regmap, a large array of `regmap_field *`, initialization data built from DT/battery info, and a cached `bd9995x_state`; `bd9995x_regmap_config` uses paged register windows via `MAP_SET`, 16-bit little-endian values, and explicit readonly/volatile access tables.
- Dependencies: `bd99954-charger.h` for register/field definitions, power-supply core, `linear_range` helpers for property-to-register encoding, device properties `rohm,vsys-regulation-microvolt`, `rohm,vbus-input-current-limit-microamp`, `rohm,vcc-input-current-limit-microamp`, and battery info from `power_supply_get_battery_info()`.
- Integration role: `probe()` builds the regmap and field map, verifies chip ID/revision, registers the power supply early so battery info can be queried, derives encoded init values from firmware properties, hard-resets/reinitializes the chip, caches initial state, and installs one threaded IRQ handler.
- Risks/study notes: the driver intentionally resets and fully reprograms the chip at probe, so bootloader/firmware charger state is not preserved; missing required DT properties are treated as probe failures; the IRQ thread takes a conservative “ack everything relevant, then re-read whole state” approach rather than decoding each interrupt semantically.
