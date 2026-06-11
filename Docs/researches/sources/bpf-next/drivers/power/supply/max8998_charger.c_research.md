# Research: sources/bpf-next/drivers/power/supply/max8998_charger.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max8998_charger.c`
Purpose: minimal MAX8998/LP3974 battery/charger-status driver, exposing presence, online, and status from PMIC status registers and applying a few charger policy settings from platform data at probe. `struct max8998_battery_data` just holds the parent MFD pointer and registered battery supply; probe validates platform data, then programs EOC, restart threshold, and full-timeout fields in charger registers. Runtime behavior is read-only and entirely register-derived through `max8998_battery_get_property()`. Integration is platform/MFD oriented with no DT parsing and no IRQ/event logic.

Risks/study notes: the driver depends completely on platform data for charger tuning and rejects unsupported values early. Because there is no IRQ or notifier path, state changes are purely poll-driven from `STATUS2`.
