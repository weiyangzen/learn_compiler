# Research: sources/bpf-next/drivers/power/supply/max1720x_battery.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max1720x_battery.c`
Purpose: I2C fuel-gauge driver for MAX17201/MAX17205 using one volatile regmap for runtime registers and an ancillary I2C address plus second regmap for nonvolatile/NVMEM access. `struct max1720x_device_info` holds both regmaps and calibrated `rsense`; the `power_supply` side is implemented in `max1720x_battery_get_property()`, while `max1720x_probe_nvmem()` registers a read-only NVMEM provider with many named cells mirroring the chip’s nonvolatile layout. Important symbols are the regmap access tables, the register-to-unit helpers (`max172xx_*_to_ps()`), and model detection via `MAX172XX_DEV_NAME` field decoding rather than OF compatibles. Integration role is broader than a simple battery driver: it also exports calibration/model data to other kernel consumers through NVMEM and adds custom temperature sysfs attributes backed by nonvolatile registers.

Risks/study notes: `POWER_SUPPLY_PROP_HEALTH` clears alert bits with `regmap_set_bits()` after reading status, so health queries have side effects. `POWER_SUPPLY_PROP_PRESENT` intentionally converts I2C read failure into “not present,” which is user-friendly but conflates bus faults with absence; RSense fallback to 10 mOhm also hides calibration problems.
