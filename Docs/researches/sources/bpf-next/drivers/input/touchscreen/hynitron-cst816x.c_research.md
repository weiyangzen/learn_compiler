# Research: sources/bpf-next/drivers/input/touchscreen/hynitron-cst816x.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/hynitron-cst816x.c`
- Purpose: compact I2C driver for Hynitron CST816x, reporting single-touch coordinates plus optional gesture-to-key events.
- Important symbols: `cst816x_touch` packed payload, `cst816x_gest_idx()` gesture mapping, optional `linux,keycodes` parsing, and IRQ handler that reports ABS_X/ABS_Y and `BTN_TOUCH`.
- Dependencies/integration: optional reset GPIO, I2C register read helper, one OF/I2C compatible (`cst816s`), and classic single-touch input setup.
- Risks/study notes: gesture mapping assumes key array slots for gestures 0x01..0x04 and long-press/default; if `keycodes` are absent or sparse, gesture indexing merits care.
