# Research: sources/bpf-next/drivers/input/keyboard/st-keyscan.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/st-keyscan.c`
STMicroelectronics keyscan driver for hardware that exposes the whole matrix as a 16-bit state register. DT supplies rows, columns, and optional `st,debounce-us`; open/start programs debounce and dimensions, and the IRQ XORs `last_state` against the current `KEYSCAN_MATRIX_STATE` to report changes through the auto-built keymap. Integration is OF-only (`st,sti-keyscan`) with sleep wake capability; hard limit is `ST_KEYSCAN_MAXKEYS == 16`, so larger matrices are out of scope in this implementation.
