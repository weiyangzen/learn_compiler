# Research: sources/bpf-next/drivers/input/touchscreen/tsc200x-core.h

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/tsc200x-core.h`
- Purpose: shared register, bitfield, default-value, and API definitions for the TSC200x family.
- Important symbols: command bits (`TSC200X_CMD_*`), register offsets (`TSC200X_REG_*`), configuration defaults (`TSC200X_CFR*_INITVALUE`), touch defaults (`MAX_12BIT`, fuzz, resistor, SPI max speed, pen-up timeout), and exported interfaces `tsc200x_regmap_config`, `tsc200x_pm_ops`, `tsc200x_groups`, `tsc200x_probe()`.
- Dependencies/integration: consumed by `tsc2004.c`, `tsc2005.c`, and `tsc200x-core.c`.
- Study notes: this header is the authoritative map for controller programming and for what the wrappers must provide to the core.
