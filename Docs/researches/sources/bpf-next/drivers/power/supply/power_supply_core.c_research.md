# Research: sources/bpf-next/drivers/power/supply/power_supply_core.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/power_supply_core.c`
- Purpose: core implementation of the Linux power-supply class: device registration, change propagation, supplier graph handling, extension dispatch, battery-info parsing, hwmon/LED/thermal hookups, and helper APIs.
- Important symbols: `power_supply_changed()` and `power_supply_changed_work()` for event fanout; `__power_supply_get_property()` / `__power_supply_set_property()` for descriptor, battery-info, and extension dispatch; `__power_supply_register()` for class device creation.
- Configuration and dependencies: integrates with sysfs groups, thermal zones, hwmon, LED triggers, OF/fwnode supply graphs, notifier chains, and optional static battery databases (`samsung-sdi-battery.h`).
- Integration role: every driver here eventually reaches this file via `devm_power_supply_register()`; it also parses `monitored-battery` fwnode data into `struct power_supply_battery_info`, making constant design properties available even when the driver itself does not implement them.
- Design details: registration defers the first `power_supply_changed()` until after probe using `deferred_register_work`; `use_cnt`/`initialized` gate property access during setup and teardown; supplier discovery supports both `supplied_to` and `supplied_from` models.
- Risks and study notes: `power_supply_get_battery_info()` is large and policy-heavy, translating DT/fwnode properties into API properties by naming convention; extension dispatch precedes descriptor access, so extension property collisions are explicitly blocked at registration time.
