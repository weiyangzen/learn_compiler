# Research: sources/bpf-next/drivers/leds/leds-netxbig.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-netxbig.c`
- Purpose: LED driver for LaCie 2Big/5Big boards using a GPIO extension bus and board-described mode tables.
- Important symbols/config: `netxbig_gpio_ext`, `netxbig_led_mode` enum, timer table `netxbig_led_timer`, per-LED template `netxbig_led`.
- Core behavior: GPIO extension logic multiplexes address/data/enable lines to write board CPLD/register state; each LED has a mode register, brightness register, and optional SATA activity mode exposed via `sata` sysfs attribute.
- Integration role: probe parses DT for a `gpio-ext` phandle, optional `timers` array, and child LED nodes defining `mode-addr`, `bright-addr`, `max-brightness`, and `mode-val` pairs.
- Dependencies: GPIO descriptors obtained from another platform device, OF helpers, LED core.
- Risks/study notes: no hardware readback, so initial `brightness`/`sata` sysfs state may not match actual hardware; shared brightness registers across SATA LEDs are explicitly called out.
