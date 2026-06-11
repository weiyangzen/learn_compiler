# Research: sources/bpf-next/drivers/power/supply/max77693_charger.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max77693_charger.c`
Purpose: charger driver for MAX77693 as a platform/MFD child, exposing charger state and several tunables through both `power_supply` properties and custom sysfs knobs. `struct max77693_charger` stores DT-derived defaults such as constant voltage, min system voltage, thermal regulation, battery overcurrent, and charge-input threshold; `max77693_reg_init()` unlocks protected registers and programs safe defaults plus board-specific values. Read path helpers decode charger state, charge type, health, presence, online state, and current limits from PMIC registers. Integration spans the power-supply core, DT properties prefixed `maxim,*`, MFD regmap definitions, and three manual device attributes for fast-charge timer/top-off settings.

Risks/study notes: sysfs files are manually created/removed rather than grouped with devm helpers, so probe error handling must stay correct; this file does that, but it is more fragile than attribute groups. Register writes happen immediately at probe and assume the parent MFD is already fully initialized; board data validation is mostly range-based and will reject unsupported values rather than clamp them.
