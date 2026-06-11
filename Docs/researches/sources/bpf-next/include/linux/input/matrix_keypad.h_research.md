# Research: sources/bpf-next/include/linux/input/matrix_keypad.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/input/matrix_keypad.h`
Purpose: common matrix-keypad keymap encoding and parsing helpers.  
Important symbols: `KEY()/KEY_ROW()/KEY_COL()/KEY_VAL()`, `MATRIX_SCAN_CODE()`, `struct matrix_keymap_data`, and helpers to build keymaps or parse DT properties.  
Dependencies/integration: used by many keypad drivers and board descriptions to convert row/column matrices into Linux keycodes.  
Risks/study notes: row/column packing uses fixed-width fields and max 32x32 assumptions; drivers must keep `row_shift` and matrix dimensions consistent.
