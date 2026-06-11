# Research: sources/bpf-next/drivers/leds/leds-mlxcpld.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-mlxcpld.c`
- Purpose: Mellanox board LED driver using direct LPC/CPLD I/O rather than regmap.
- Important symbols/config: hard-coded color codes/blink offsets, profile tables `mlxcpld_led_default_profile` and `_msn2100_profile`, DMI-based platform detection.
- Core behavior: low/high nibble of CPLD registers encode LED color/blink mode; `mlxcpld_led_store_hw()` reads a CPLD byte with `inb`, updates one nibble, writes it back with `outb`; blink supports only 3 Hz or 6 Hz.
- Integration role: module init performs DMI vendor check, creates a simple platform device, then probes a platform driver that allocates LEDs from a chosen profile.
- Dependencies: x86 I/O port access, DMI, platform device self-registration, LED class.
- Risks/study notes: driver keeps global singleton state (`mlxcpld_led`); profiles are board-specific and compiled in; direct port I/O and self-created platform device make this tightly platform-bound.
