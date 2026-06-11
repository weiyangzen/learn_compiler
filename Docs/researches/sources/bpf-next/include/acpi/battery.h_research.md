# Research: sources/bpf-next/include/acpi/battery.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/battery.h`
- Purpose: small ACPI battery extension interface exposing battery class name, notify codes, and a hook registration mechanism for consumers that want to attach behavior to ACPI batteries.
- Important symbols: `ACPI_BATTERY_NOTIFY_*`, `struct acpi_battery_hook` with add/remove callbacks, and registration helpers including `devm_battery_hook_register`.
- Dependencies/integration: depends on Linux device/power-supply core types and a linked-list hook model; integration point is the ACPI battery driver invoking registered hooks as batteries appear/disappear.
- Risks/study notes: hook lifetime and ordering matter because callbacks receive `struct power_supply *` objects that must remain valid. The `devm_` variant indicates intended use in managed driver lifecycles.
