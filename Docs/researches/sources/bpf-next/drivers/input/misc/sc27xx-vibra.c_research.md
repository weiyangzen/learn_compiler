# Research: sources/bpf-next/drivers/input/misc/sc27xx-vibra.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/sc27xx-vibra.c`
Spreadtrum SC27xx vibrator driver exposing memless `FF_RUMBLE`, but using rumble strength only as on/off state. Important data is split between SoC-specific bitfield layouts in `struct sc27xx_vibra_data` and runtime state in `struct vibra_info`; `sc27xx_vibra_set()` updates PMIC bits via `regmap_update_bits()`. It depends on device-match data, parent regmap, a `reg` base-address property, workqueues, and the input FF core. Integration role is a simple vibrator switch; study note is that `strength` is stored but not scaled into hardware amplitude, so FF magnitude semantics are intentionally coarse.
