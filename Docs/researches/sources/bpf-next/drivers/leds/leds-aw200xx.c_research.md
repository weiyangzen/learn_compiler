# Research: sources/bpf-next/drivers/leds/leds-aw200xx.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-aw200xx.c`
- Purpose: Large regmap-based driver for Awinic AW20036/54/72/108 matrix LED controllers, with per-LED fade brightness and optional manual dim override.
- Important symbols/config: paged register layout via `aw200xx_ranges`, per-LED sysfs `dim`, current-limit math around `GCCR`, dynamic `display_rows` derivation from child `reg`, and chip variants in `struct aw200xx_chipdef`.
- Integration/risks/study notes: depends on paged `regmap`, optional `enable` GPIO, and LED child nodes with `led-max-microamp`. Since `regmap` locking is disabled, the driver’s own mutex is essential; the current-limit choice is global and derived from the minimum valid child current request.
