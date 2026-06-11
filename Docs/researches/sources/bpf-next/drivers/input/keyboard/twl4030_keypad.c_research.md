# Research: sources/bpf-next/drivers/input/keyboard/twl4030_keypad.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/twl4030_keypad.c`
TWL4030 family matrix keypad driver using the TWL I2C accessor layer and controller-side key decoding. It programs debounce/timeout/edge behavior, reads row bitmasks from `KEYP_FULL_CODE_*`, applies a special extra pseudo-column for rows tied to ground (`twl4030_col_xlate()`), rejects ghost states, and reports matrix changes with MSC_SCAN. Integration is as a platform child of the TWL MFD with OF compatible `ti,twl4030-keypad`; the extra-ground-column convention is the main study detail because it changes the effective keymap width beyond the physical column count.
