# Research: sources/bpf-next/drivers/regulator/tps65219-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps65219-regulator.c`
Purpose: TPS65214/15/19 shared regulator driver with per-chip descriptor tables and a fairly rich IRQ-to-regulator-event bridge. Important symbols are the chip-specific `regulator_desc` arrays, `tps65219_set_mode()/get_mode()`, `tps65219_regulator_irq_handler()`, and `chip_info_table[]` selecting both regulator layouts and IRQ name/event maps. Dependencies/integration: platform child of TPS65219 MFD, regmap-backed regulator core, platform-named IRQ resources used to emit `regulator_notifier_call_chain()` events. Risks/study notes: IRQ handlers for named fault events allocate `irq_data` but never populate `rdev`, so notifier calls appear to receive an uninitialized/null regulator handle; mode semantics also look inverted (`set_mode(NORMAL)` sets a bit while `get_mode()` interprets the bit as standby).
