# Research: sources/bpf-next/net/rfkill/rfkill-gpio.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rfkill/rfkill-gpio.c`
- Purpose: generic GPIO-backed RFKill platform driver with optional clock gating.
- Important symbols/configuration: `struct rfkill_gpio_data` tracks reset/shutdown GPIOs, RFKill device, and optional clock; `rfkill_gpio_set_power()` is the driver’s `set_block` op; ACPI GPIO mapping defaults are provided for GPS-like devices; `default-blocked` property initializes software-blocked state.
- Dependencies: RFKill core API, GPIO consumer API, ACPI/OF platform data, optional clocks, DMI quirk table.
- Integration role: concrete RFKill device provider for simple platforms where radio power is controlled by GPIO lines.
- Risks: assumes at least one GPIO exists; clock enable/disable ordering is tied to block state; DMI denylist prevents loading on known-bad firmware descriptions.
- Study notes: type can come from firmware properties or ACPI match-table `driver_data`; `gpiod_direction_output(..., true)` sets an initial blocked/off posture before registration.
