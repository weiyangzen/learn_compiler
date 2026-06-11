# Research: sources/bpf-next/drivers/power/supply/power_supply_sysfs.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/power_supply_sysfs.c`
- Purpose: sysfs and uevent frontend for the power-supply class, including property enumeration, text formatting/parsing, visibility gating, and extension symlink exposure.
- Important symbols: `struct power_supply_attr`, the large `power_supply_attrs[]` table, `power_supply_format_property()`, `power_supply_store_property()`, and `power_supply_uevent()`.
- Configuration and dependencies: depends on the core property API, extension lock/read path, string helpers, and enum-to-text tables such as `POWER_SUPPLY_STATUS_TEXT` and `POWER_SUPPLY_USB_TYPE_TEXT`.
- Integration role: `power_supply_init_attrs()` materializes per-property device attributes; `power_supply_attr_groups[]` is attached to every power-supply device; uevents emit `POWER_SUPPLY_*=` environment entries for all readable properties.
- Behavior details: enum properties can be read as text, and store paths accept either enum strings or raw integers; `USB_TYPE`, `CHARGE_BEHAVIOUR`, and `CHARGE_TYPES` have special formatting to show available choices.
- Risks and study notes: generic enum stores do not automatically validate against “available values” except in dedicated helpers; uevent generation suppresses `-ENODEV`, `-ENODATA`, and `-EINVAL`, which keeps absent-battery events flowing but can also hide driver gaps.
