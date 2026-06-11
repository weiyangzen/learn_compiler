# Research: sources/bpf-next/include/linux/power/gpio-charger.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/power/gpio-charger.h`
Simple platform-data definition for a GPIO-backed charger power-supply. `gpio_charger_platform_data` provides name, `power_supply_type`, and supply relationships. Integration is with a charger driver that exports a fixed charger type/state from GPIO; risk surface is mostly stale board-data naming and raw pointer/count consistency.
