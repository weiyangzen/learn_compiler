# Research: sources/bpf-next/drivers/power/supply/power_supply_leds.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/power_supply_leds.c`
- Purpose: LED trigger integration for power-supply devices, with richer trigger sets for batteries and a simple online/offline trigger for non-battery supplies.
- Important symbols: `struct power_supply_led_trigger`, `power_supply_create_bat_triggers()`, `power_supply_update_bat_leds()`, and `power_supply_update_gen_leds()`.
- Configuration and dependencies: depends on `CONFIG_LEDS_TRIGGERS`, `led_trigger_register()`, and `power_supply_get_property()` for `STATUS` or `ONLINE`.
- Integration role: the core calls `power_supply_create_triggers()` during registration and `power_supply_update_leds()` whenever `power_supply_changed()` processing runs.
- Behavior: battery supplies get five triggers, including `charging`, `full`, blink/full-solid, and orange/green multi-color variants; generic supplies only get `<name>-online`.
- Risks and study notes: LED policy only looks at coarse power-supply state, so more nuanced charger states are lost; allocation is manual `kzalloc`/`kasprintf`, but creation/removal is centrally managed by the core.
