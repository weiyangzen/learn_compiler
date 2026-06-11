# Research: sources/bpf-next/drivers/leds/leds-pm8058.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-pm8058.c`
- Purpose: Qualcomm PM8058 LED platform driver for common, keypad, and flash LED register layouts.
- Important symbols/config: LED type constants/masks/shifts, `struct pm8058_led`, OF match data selecting LED type.
- Core behavior: brightness maps directly into bitfields of a parent regmap register; max brightness is 31 for common LEDs and 15 for keypad/flash LEDs; probe also applies DT default state (`on`, `keep`, or off).
- Integration role: OF-matched platform child using parent regmap and per-node `reg` property.
- Dependencies: regmap, OF LED helpers, platform bus.
- Risks/study notes: `pm8058_led_set()` logs via `pr_err()` rather than device-scoped logging; invalid `ledtype` silently yields no mask/value update.
