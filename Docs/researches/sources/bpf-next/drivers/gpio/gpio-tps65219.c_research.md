# Research: sources/bpf-next/drivers/gpio/gpio-tps65219.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tps65219.c`
- Purpose: GPIO/GPO driver for TPS65214 and TPS65219-family PMICs, with one special bidirectional GPIO0 and additional output-only GPOs.
- Important symbols/config: separate template chips for TPS65214 vs TPS65219, `change_dir` callback indirection, special handling of GPIO0 direction via `GENERAL_CONFIG` or `MFP_1_CONFIG`.
- Dependencies/integration: parent `struct tps65219` regmap plus platform ID table choosing the PMIC model.
- Risks/study notes: `get()`, `direction_input()`, and `direction_output()` call `tps65219_gpio_get_direction()` unconditionally, which looks wrong for the TPS65214 path that has its own direction accessor; comment mentions TPS65215, but no platform ID for it is visible here.
