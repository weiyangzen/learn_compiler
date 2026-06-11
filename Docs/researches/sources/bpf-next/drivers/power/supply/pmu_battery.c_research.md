# Research: sources/bpf-next/drivers/power/supply/pmu_battery.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/pmu_battery.c`
- Purpose: legacy Apple PMU battery class driver that registers one mains power-supply and up to `PMU_MAX_BATTERIES` battery devices from global PMU state.
- Important symbols: global `pbats[]`, `pmu_ac`, `pmu_get_ac_prop()`, `pmu_bat_get_property()`, and `pmu_bat_get_model_name()` translating PMU battery type flags.
- Configuration and dependencies: tightly coupled to old PMU/ADB core globals like `pmu_power_flags`, `pmu_battery_count`, and `pmu_batteries[]`; this file uses plain `power_supply_register()` rather than devm helpers.
- Integration role: `pmu_bat_init()` creates a synthetic platform device, registers AC first, then allocates per-battery descriptors dynamically and binds each to a power-supply instance.
- Property model: batteries expose status, presence, model name, energy/current/voltage averages, and time-to-empty; unit conversion is mostly m* to u* scaling.
- Risks and study notes: status mapping is coarse (`AC present && not charging` becomes `FULL`); lifetime is entirely manual and global, so this is older infrastructure than the newer platform/devm-based drivers in the same directory.
