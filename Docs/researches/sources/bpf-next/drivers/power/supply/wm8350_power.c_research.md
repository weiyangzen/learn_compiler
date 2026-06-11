# Research: sources/bpf-next/drivers/power/supply/wm8350_power.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/wm8350_power.c`
- Purpose/integration: WM8350 combined AC/USB/battery driver plus charger policy application and charger-state sysfs file; determines active supply source from multiple PMIC state/override registers and reconfigures fast/trickle limits according to a `wm8350_charger_policy`.
- Key points/risks: charger IRQ handler is central, reacting to charger lifecycle events and external supply feedback, and may re-run `wm8350_charger_config()` before notifying all supplies. Study notes: there is little probe-time error checking around `wm8350_init_charger()` and several behavior decisions depend on opaque platform policy fields/macros from the WM8350 MFD headers.
