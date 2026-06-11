# Research: sources/bpf-next/drivers/regulator/max20411-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max20411-regulator.c`
- Purpose: single-output buck regulator driver for MAX20411, mainly providing voltage selection and ramp timing.
- Important symbols/config: voltage mapping is linear from `MAX20411_BASE_UV` with `MAX20411_UV_STEP`; descriptor `max20411_desc` uses `vsel_reg=0x7` and slew/ramp metadata from register `0x6`; `max20411_enable_time()` computes startup time from current programmed voltage and one of `max20411_slew_rates[]`.
- Dependencies/integration: `devm_regmap_init_i2c`, `of_get_regulator_init_data()`, direct `gpiod_get(..., "enable", GPIOD_ASIS)`, then `devm_regulator_register`; only one regulator is registered from the device node itself, not a child `regulators` container.
- Risks/study notes: driver hard-fails if regulator init data is absent; `gpiod_get()` is not device-managed here, so lifetime relies on regulator core path rather than explicit cleanup; no explicit enable/disable ops, so it models a programmable rail more than a full power gate.
