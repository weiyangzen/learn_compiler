# Research: sources/bpf-next/drivers/leds/leds-ns2.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-ns2.c`
- Purpose: dual-GPIO LED driver for LaCie Network Space v2-style CPLD-controlled LEDs.
- Important symbols/config: `ns2_led_modval` packed mode map, `NS_V2_LED_{OFF,ON,SATA}`, per-LED `sata` sysfs attribute.
- Core behavior: each LED mode is encoded by a `(cmd_level, slow_level)` pair from `modes-map`; brightness chooses OFF/ON/SATA depending on current `sata` flag, and current hardware mode is probed at registration time.
- Integration role: probe walks child fwnodes and registers one LED per child, each with `cmd` and `slow` GPIOs plus mode map from firmware properties.
- Dependencies: GPIO descriptors, firmware node property parsing, optional sleeping GPIO handling.
- Risks/study notes: driver assumes mode mapping fully covers current hardware state; `modes-map` is read by casting into a packed struct array, so layout assumptions are explicit and brittle.
