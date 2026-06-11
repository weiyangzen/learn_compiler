# Research: sources/bpf-next/drivers/input/keyboard/tc3589x-keypad.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/tc3589x-keypad.c`
TC35893 keypad child driver layered on the TC3589x MFD. It validates row/col counts, programs keypad size, debounce/settle, GPIO pull-ups, and FIFO IRQ masks, then decodes FIFO event bytes into matrix scan codes using `MATRIX_SCAN_CODE()`. Integration is OF-based (`keypad,num-columns`, `keypad,num-rows`, `linux,keymap`, optional debounce/no-autorepeat/wakeup) and depends on `tc3589x_reg_*` / `tc3589x_set_bits`; suspend/resume behavior is subtle because `keypad_stopped` also gates whether wakeup handling toggles IRQ wake versus re-enabling hardware.
