# Research: sources/bpf-next/drivers/hwmon/pmbus/Kconfig

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/Kconfig`
Purpose: Kconfig menu for PMBus support and individual PMBus hwmon drivers/regulator add-ons.

- Important symbols/config: `menuconfig PMBUS` enables the PMBus core; `SENSORS_PMBUS` is the generic fallback driver; many chip-specific tristates and optional regulator bools/tristates depend on their base sensor driver.
- Integration role: governs both the shared `pmbus_core` and a large catalog of vendor-specific device drivers in this directory.
- Risks: mixed indentation exists in a few entries (`MP2891`, `MP2925`), though semantically still straightforward; some regulator configs default-enable based on their sensor config.
- Study notes: this subtree mixes pure hwmon drivers, hwmon+regulator hybrids, and PSU/fan-control modules under one PMBus umbrella.
