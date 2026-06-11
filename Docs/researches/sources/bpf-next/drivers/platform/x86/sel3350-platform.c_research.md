# Research: sources/bpf-next/drivers/platform/x86/sel3350-platform.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/sel3350-platform.c`
- Purpose: platform support for the SEL-3350 mainboard, creating GPIO-backed LEDs and two GPIO-backed mains power-supply devices.
- Important symbols/configuration: GPIO lookup tables map Broxton community pins to `leds-gpio` and to ACPI device `SEL0003`; `sel3350_power_get_property()` derives `HEALTH`, `PRESENT`, and `ONLINE` from paired detect/good GPIOs; `sel3350_leds_pdata` enumerates ten LEDs.
- Dependencies/integration: uses ACPI match `SEL0003`, GPIO descriptor lookup tables, `leds-gpio` child platform device registration, and `power_supply` registration for A/B PSUs.
- Risks: probe manually adds global lookup tables and a child platform device, so cleanup ordering matters; the power-supply semantics assume active-low detect/good wiring exactly as declared in the lookup table.
- Study notes: useful example of composing generic subsystem drivers from lookup tables rather than implementing LED logic directly.
