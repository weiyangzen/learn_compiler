# Research: sources/bpf-next/drivers/power/supply/lp8788-charger.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/lp8788-charger.c`
- Purpose: LP8788 MFD charger/battery subdriver that combines charger register state, optional IIO ADC channels, IRQ fan-in through the parent irqdomain, and custom sysfs diagnostics.
- Important symbols/config: charger/battery properties come from `LP8788_CHG_STATUS`, `IDCIN`, `IBATT`, `VTERM`, and optional ADC channels; `lp8788_update_charger_params()` writes platform-specified charger register overrides; sysfs attributes expose decoded charger state and EOC timing/level.
- Dependencies/integration: depends on parent `struct lp8788`, parent irqdomain resources named `LP8788_CHG_IRQ` / `LP8788_PRSW_IRQ` / `LP8788_BATT_IRQ`, optional platform data with `max_vbatt_mv`, ADC channel names, charger event callback, and two power-supply registrations (`"charger"`, `"main_batt"`).
- Risks/study notes: many helper/sysfs paths read registers without checking errors; battery capacity is a linear VBAT-to-`max_vbatt_mv` estimate unless the charger is already in maintenance; sysfs state decoding assumes the register value indexes a valid description string.
