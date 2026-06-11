# Research: sources/bpf-next/drivers/power/supply/charger-manager.c

Source group: `group-003104-a096db48d8bb`
Grouped report: `Docs/researches/groups/group-003104-a096db48d8bb_research.md`

## `sources/bpf-next/drivers/power/supply/charger-manager.c`
- Purpose: policy layer that synthesizes a battery power-supply from existing charger/fuel-gauge supplies, manages charger regulators, and keeps charging safe across runtime and suspend.
- Important symbols/config: `charger_desc`-driven configuration, global monitor/poll/alarm state, extcon cable mapping table, and synthetic power-supply descriptor `psy_default`; DT parsing consumes `cm-*` properties for supply names, polling mode/interval, full-charge thresholds, thermal policy, charge-duration limits, regulator list, and per-cable extcon/current-limit data.
- Dependencies/integration: runtime lookups of other `power_supply` devices by name, regulator consumers, extcon notifiers, optional thermal zones, RTC alarmtimer, platform driver registration, and a custom workqueue.
- Behavior: `cm_monitor()` derives target status from external power, temperature, full-charge heuristics, and elapsed charging/discharging time, then enables/disables regulators and updates the synthetic battery status; suspend path can replace polling with a wake alarm.
- Risks/study notes: the design is name-coupled and repeatedly calls `power_supply_get_by_name()`, so missing/renamed supplies break policy at runtime; `cm_get_battery_temperature_by_psy()` type-puns an `int *` as `union power_supply_propval *`; forced regulator disable in emergency paths is intentionally invasive and can override external users; the synthetic power-supply’s optional properties depend on what the referenced fuel gauge happens to support.
