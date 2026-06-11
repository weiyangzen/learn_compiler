# Research: sources/bpf-next/drivers/input/keyboard/spear-keyboard.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/spear-keyboard.c`
SPEAr internal keyboard controller driver with fixed 16x16 scan-code space and single-event register reads from `DATA_REG`. `st,mode` is required, open programs the controller based on the keypad clock rate, the IRQ reports a press and auto-releases the previous `last_key`, and PM can reprogram clock-derived timing for suspend wake. Integration is a platform driver using `matrix_keypad_build_keymap()` and `BUS_HOST`; visible design bias is toward one active key at a time rather than full matrix state tracking.
