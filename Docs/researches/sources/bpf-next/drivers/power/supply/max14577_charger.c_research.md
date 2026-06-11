# Research: sources/bpf-next/drivers/power/supply/max14577_charger.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/max14577_charger.c`
- Purpose: charger-status/configuration driver for Maxim MAX14577/MAX77836, programming charger registers from DT and exporting battery-style charging state.
- Important symbols/config: `max14577_charger_reg_init()` enables charger detection, charger operation, CV/EOC/fast-charge parameters, fast-charge timer, and OVP based on `struct max14577_charger_platform_data`; `maxim_get_charger_type()` normalizes MUIC `CHGTYP` values across the two chip families; sysfs attribute `fast_charge_timer` reads/writes `CHGCTRL1`.
- Dependencies/integration: child platform driver under the parent Max14577 MFD/regmap, DT-only parameter parsing (`maxim,constant-uvolt`, `maxim,fast-charge-uamp`, `maxim,eoc-uamp`, `maxim,ovp-uvolt`), and one `power_supply` named `"max14577-charger"`.
- Risks/study notes: despite the `pdata` field, probe effectively requires OF data; `POWER_SUPPLY_PROP_PRESENT` is hard-coded to 1 because the hardware does not report battery presence; sysfs file creation is manual rather than devm-managed.
