# Research: sources/bpf-next/drivers/power/supply/olpc_battery.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/olpc_battery.c`
- Purpose: OLPC XO battery/AC driver that queries the embedded controller directly and exposes both a mains supply (`olpc_ac`) and a battery supply (`olpc_battery`).
- Important symbols: EC command IDs like `EC_BAT_VOLTAGE`, `EC_BAT_STATUS`, `EC_BAT_EEPROM`; `struct olpc_battery_data` tracks protocol generation and endianness; `ecword_to_cpu()` abstracts firmware byte order.
- Configuration and dependencies: depends on `olpc_ec_cmd()`, OLPC EC wakeup helpers, OF compatibles `olpc,xo1-battery` / `olpc,xo1.5-battery`, and firmware revision probing to choose `new_proto` and `little_endian`.
- Integration role: `olpc_bat_get_property()` maps EC fields into power-supply properties, including status, health, manufacturer, chemistry, voltage/current/temperature, and serial; sysfs adds an `error` attribute and raw EEPROM binary dump.
- Visible policy: XO-1 and XO-1.5 expose different property sets; several values are derived from hardcoded manufacturer/technology tables rather than battery-provided design metadata.
- Risks and study notes: unknown EC error/manufacturer/chemistry codes often return `-EIO`; the static mutable `olpc_bat_desc` is rewritten in probe, which assumes effectively single-instance usage; EEPROM reads are byte-at-a-time and bypass the normal property path.
