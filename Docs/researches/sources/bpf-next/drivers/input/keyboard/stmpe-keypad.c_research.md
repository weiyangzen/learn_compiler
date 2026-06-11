# Research: sources/bpf-next/drivers/input/keyboard/stmpe-keypad.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/stmpe-keypad.c`
Keypad child driver for STMPE MFD parts, parameterized by `stmpe_keypad_variant` to describe FIFO width, row/column GPIO capabilities, auto-increment, and pull-up requirements. It parses matrix-keypad properties, derives which row/col pins are actually used from non-`KEY_RESERVED` keymap entries, programs alt-functions and scan/debounce registers, and drains FIFO bytes into MSC_SCAN + EV_KEY reports. Integration depends on parent STMPE services (`stmpe_enable`, `stmpe_set_altfunc`, block/reg reads); the key thing to study is variant-dependent GPIO mapping and the fact that only normal key FIFO bytes are decoded here.
