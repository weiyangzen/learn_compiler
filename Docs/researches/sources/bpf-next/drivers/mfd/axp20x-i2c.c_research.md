# Research: sources/bpf-next/drivers/mfd/axp20x-i2c.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/axp20x-i2c.c`
- Purpose: I2C transport frontend for the X-Powers AXP20x family.
- Important symbols: `axp20x_i2c_probe()`, OF and ACPI match tables, delegation to `axp20x_match_device()` and `axp20x_device_probe()`.
- Dependencies/config: match data must identify a supported PMIC variant; regmap is created from the core-selected config.
- Integration role: allocates `struct axp20x_dev`, fills transport fields, selects variant metadata via shared core, initializes I2C regmap, and hands off to the common core; remove delegates to `axp20x_device_remove()`.
- Risks: thin wrapper, so all policy and most failure modes come from the shared core.
- Study notes: ACPI support is only for `INT33F4`/AXP288 on this transport.
