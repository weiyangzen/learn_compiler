# Research: sources/bpf-next/include/dt-bindings/input/cros-ec-keyboard.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/input/cros-ec-keyboard.h`
Purpose: canned ChromeOS EC keyboard matrix maps; symbols: `CROS_STD_TOP_ROW_KEYMAP`, `CROS_STD_MAIN_KEYMAP`, and V30 variants expanding to many `MATRIX_KEY(..., KEY_...)` entries; deps: implicit dependency on `MATRIX_KEY` and `KEY_*` definitions, but no include here; role: reusable DTS keymap fragments; risk/study note: inclusion order matters, and the macros encode sparse matrix positions rather than a simple row-major table.
