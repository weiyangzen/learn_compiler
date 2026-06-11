# Research: sources/bpf-next/drivers/input/keyboard/tca8418_keypad.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/tca8418_keypad.c`
Driver for the TI TCA8418 I2C keypad expander. It configures row/column pins into keypad mode, enables column debouncing, services the chip FIFO in a threaded IRQ, converts 1-based event codes into `(row,col)` coordinates, and uses the matrix-keymap helper for keycode expansion. Integration is via I2C / OF `ti,tca8418`; study notes are the overflow warning-only behavior and the custom row/column decode math around `TCA8418_MAX_COLS`.
