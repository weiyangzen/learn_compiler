# Research: sources/bpf-next/drivers/platform/x86/meraki-mx100.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/meraki-mx100.c`
- Purpose: Board file for Cisco Meraki MX100, registering GPIO-backed LEDs and a reset button via software nodes.
- Important symbols: `tink_swnodes[]`, per-LED `property_entry` tables, reset key node, DMI table `tink_systems`, `tink_board_init()`.
- Dependencies/integration: Uses software node/property APIs plus generic `leds-gpio` and `gpio-keys-polled` platform drivers. Also directly pokes I/O port `0x530` to force GPIO60 into GPIO mode.
- Behavior details: On matching DMI, registers the node graph, instantiates the LED and key platform devices, and undoes that on exit.
- Risks: The raw `inl/outl` GPIO setup is chipset- and register-layout-specific. This file assumes the Intel GPIO controller is exposed as `gpio_ich`.
- Study notes: There is almost no runtime logic; the value is in the declarative topology encoded through software nodes.
