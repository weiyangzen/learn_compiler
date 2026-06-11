# Research: sources/bpf-next/drivers/thermal/loongson2_thermal.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/loongson2_thermal.c`
Loongson-2 thermal driver that supports 2K1000 and 2K2000 variants, offers OF thermal zone registration, interrupt-driven updates, and low/high trip programming through device registers. Important symbols are `loongson2_thermal_chip_data`, the per-SoC `get_temp` callbacks, `loongson2_thermal_set_trips()`, and IRQ thread handling; notable risks are suspicious threshold clamping in `loongson2_thermal_set()` and non-obvious thermal-zone registration retry logic across sensor selector indices.
