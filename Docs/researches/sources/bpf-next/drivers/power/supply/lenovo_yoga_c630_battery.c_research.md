# Research: sources/bpf-next/drivers/power/supply/lenovo_yoga_c630_battery.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/lenovo_yoga_c630_battery.c`
- Purpose: Lenovo Yoga C630 EC-backed battery/adapter driver on the auxiliary bus, with dynamic battery property schema depending on whether the EC reports capacities in mA or mWh.
- Important symbols/config: `yoga_c630_psy_update_bat_info()` reads presence, unit mode, design/full capacities, and design voltage; `yoga_c630_psy_maybe_update_bat_status()` caches remaining capacity, voltage, current, and power for `LENOVO_EC_CACHE_TIME`; two battery descriptors (`*_mA` vs `*_mWh`) are swapped at runtime if the EC unit bit changes.
- Dependencies/integration: depends on `struct yoga_c630_ec` read helpers and event notifier registration, auxiliary device IDs from `lenovo-yoga-c630.h`, and registers separate `"yoga-c630-battery"` and `"yoga-c630-adapter"` supplies.
- Risks/study notes: the code sleeps between most EC reads to mirror DSDT timing; `VOLTAGE_MIN_DESIGN` is returned from `design_voltage` without the `*1000` scaling used for live voltage, so units deserve scrutiny; error handling in refresh/re-registration paths is thin and some unregister calls can occur on partially initialized state.
