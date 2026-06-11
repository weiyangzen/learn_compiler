# Research: sources/bpf-next/drivers/power/supply/axp20x_ac_power.c

Source group: `group-003102-7b587416f1f9`
Grouped report: `Docs/researches/groups/group-003102-7b587416f1f9_research.md`

## `sources/bpf-next/drivers/power/supply/axp20x_ac_power.c`
- Purpose: OF-platform power-supply driver for AC input on AXP20x, AXP22x, and AXP813 PMICs; exposes ACIN state and, on some variants, AC voltage/current and path-control knobs.
- Important symbols/configuration: `struct axp20x_ac_power` holds `regmap`, `power_supply`, optional IIO channels, and a flexible IRQ array; `AXP20X_PWR_STATUS_*` bits drive `HEALTH/PRESENT/ONLINE`; AXP813 adds `AXP813_ACIN_PATH_CTRL` decoding for `ONLINE`, `VOLTAGE_MIN`, and `INPUT_CURRENT_LIMIT`.
- Dependencies: power-supply core, regmap, parent `axp20x_dev`, optional IIO channels `"acin_v"` / `"acin_i"`, OF match data via `struct axp_data`, and named platform IRQs (`ACIN_PLUGIN`, `ACIN_REMOVAL`).
- Integration role: `probe()` binds to an MFD child, registers the `power_supply`, then requests virqs from the parent regmap-IRQ controller; suspend/resume keep only the plugin IRQ wake-capable.
- Risks/study notes: unit conversions are manual (IIO mV/mA to power-supply uV/uA); AXP813 setters accept only narrow encoded ranges; `ONLINE` on AXP813 is a combined interpretation of status bits plus `ACIN_PATH_SEL`, so “available” and “enabled” are intentionally distinct.
