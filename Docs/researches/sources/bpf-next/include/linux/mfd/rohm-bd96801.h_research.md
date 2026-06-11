# Research: sources/bpf-next/include/linux/mfd/rohm-bd96801.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/rohm-bd96801.h`
Register/IRQ definition header for BD96801 with watchdog, PMIC state, lock/unlock, ERRB/INTB interrupt register windows, and flattened IRQ enums for each fault source. Important symbols are the split between physical lines (`INTB`, `ERRB`), the mask bits for system/buck/LDO faults, and `BD96801_MAX_REGISTER` for regmap bounds. Risk centers on sparse per-register bit usage: LDO INTB blocks only use selected bits, so generic loops must not assume contiguous mappings.
