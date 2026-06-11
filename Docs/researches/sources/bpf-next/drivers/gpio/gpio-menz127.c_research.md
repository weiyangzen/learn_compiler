# Research: sources/bpf-next/drivers/gpio/gpio-menz127.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-menz127.c`
- Purpose: MCB-bus GPIO driver for MEN 16Z127-family devices, built on `gpio_generic_chip` and extended with debounce and open-drain/push-pull config.
- Important symbols/configuration: MEN register offsets; model IDs `MEN_Z127_ID`, `MEN_Z034_ID`, `MEN_Z037_ID`; `men_z127_debounce()`, `men_z127_set_single_ended()`, `men_z127_set_config()`.
- Dependencies/integration: MCB device memory allocation/release, `devm_ioremap()`, `gpio_generic_chip_init()`, `devm_gpiochip_add_data()`.
- Risks/study notes: debounce math rounds requested microseconds to 50 us hardware units; visible inconsistency: `men_z127_debounce()` has a code path for `debounce == 0` to disable debounce, but the upfront `MEN_Z127_DB_IN_RANGE()` check rejects 0.
