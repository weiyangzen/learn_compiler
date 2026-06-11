# Research: sources/bpf-next/drivers/mfd/tps65911-comparator.c

Source group: `group-002296-93dc5b7ee173`
Grouped report: `Docs/researches/groups/group-002296-93dc5b7ee173_research.md`

## `sources/bpf-next/drivers/mfd/tps65911-comparator.c`
- Purpose: simple platform child for TPS65911 comparator thresholds, programming two comparator registers and exposing read-only sysfs threshold attributes.
- Important symbols/config: `COMP_VSEL_TABLE[]` maps register indices to millivolts; `comp_threshold_set()` chooses the smallest supported threshold not below the requested voltage; `DEVICE_ATTR(comp1_threshold)` and `DEVICE_ATTR(comp2_threshold)` expose current programmed values.
- Dependencies: parent `struct tps65910` regmap, platform data `struct tps65910_board` for `vmbch_threshold` and `vmbch2_threshold`, platform driver name `"tps65911-comparator"`.
- Integration role: consumes thresholds parsed or provided by the parent board data and provides a lightweight userspace inspection surface.
- Risks: no writable sysfs interface; `comp_threshold_set()` assumes the voltage table is monotonic and can overshoot to `uV_max`; remove retrieves parent drvdata but does not use it.
- Study notes: despite the name, the file is narrowly about threshold programming and sysfs exposure, not IRQ handling.
