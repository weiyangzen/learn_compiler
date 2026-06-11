# Research: sources/bpf-next/drivers/regulator/max20086-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max20086-regulator.c`
- Purpose: I2C regulator driver for MAX20086..MAX20089 camera power protectors, exposing up to 4 switchable outputs as regulator framework supplies and using a shared optional `enable` GPIO.
- Important symbols/config: `struct max20086_chip_info` selects device ID and output count; `MAX20086_REGULATOR_DESC()` builds four `OUTn` descriptors mapped onto `MAX20086_REG_CONFIG`; `max20086_parse_regulators_dt()` requires a `regulators` child and derives `boot_on`/`always_on` state from matched regulator init data.
- Dependencies/integration: built on `regmap`, `i2c`, `of_regulator_match`, `devm_regulator_register`; `max20086_i2c_probe()` validates silicon via `MAX20086_REG_ID`, disables all interrupts in `MAX20086_REG_MASK`, then registers only the outputs valid for the matched chip variant.
- Risks/study notes: no IRQ/status handling yet, so faults are masked rather than surfaced; missing `regulators` DT node is fatal; regulator enable state depends on both config bits and the external `ena_gpiod`, so board power sequencing matters.
