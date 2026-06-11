# Research: sources/bpf-next/drivers/regulator/tps65023-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps65023-regulator.c`
Purpose: Multi-regulator I2C PMIC driver for TPS65020/21/23 variants, using descriptor tables to model which DCDC is the adjustable core rail on each chip. Important symbols are `struct tps_driver_data`, the `TPS65023_REGULATOR_DCDC/LDO` macros, variant descriptor arrays, and `tps65023_dcdc_get/set_voltage_sel()` which only allow voltage changes on `core_regulator`. Dependencies/integration: regmap-backed i2c driver, multiple regulator registrations from one client, variant selection through `i2c_device_id`/OF match data. Risks/study notes: non-core DCDCs may report `0` or reject set attempts rather than exposing a clearer fixed-regulator abstraction; probe uses `id->driver_data`, so matching path correctness is central.
