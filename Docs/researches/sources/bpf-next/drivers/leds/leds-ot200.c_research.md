# Research: sources/bpf-next/drivers/leds/leds-ot200.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-ot200.c`
- Purpose: platform LED driver for Bachmann OT200 front/back panel LEDs using raw I/O ports.
- Important symbols/config: static `leds[]` table maps ten named LEDs to ports `0x49` or `0x5a` plus bit masks; global cached bytes `leds_back` and `leds_front`.
- Core behavior: `ot200_led_brightness_set()` updates the cached byte for the relevant port under spinlock and writes it with `outb`; probe registers all LEDs and seeds hardware state to “front off, init on”.
- Integration role: simple platform driver with no DT/ACPI parsing.
- Dependencies: port I/O, LED class, platform bus.
- Risks/study notes: cache is required because hardware state cannot be read back; static global arrays/state imply singleton assumptions.
