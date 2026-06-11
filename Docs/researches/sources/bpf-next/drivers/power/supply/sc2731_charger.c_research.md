# Research: sources/bpf-next/drivers/power/supply/sc2731_charger.c

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/sc2731_charger.c`
- Spreadtrum SC2731 platform charger driver using parent `regmap` plus USB PHY notifications; it exposes a USB charger `power_supply` with status, constant-charge current, and input-current limit, and starts/stops charging asynchronously in a work item when the PHY reports charger-current changes.
- Important symbols are the SC2731 charger register layout, the coarse current-limit encoding in `SC2731_CHG_CFG5`, current programming in 50 mA steps, and `sc2731_charger_hw_init()` which pulls termination current/voltage from `power_supply_get_battery_info()` or falls back to hardcoded defaults.
- Integration/risk notes: DT must provide `reg` and a `phys` phandle; the driver consumes charger-current limits from `usb_phy_get_charger_current()`. Visible bug: probe never stores `info` with `platform_set_drvdata()`, but remove uses `platform_get_drvdata()`, so notifier cleanup depends on uninitialized driver data.
