# Research: sources/bpf-next/drivers/input/keyboard/max7360-keypad.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/max7360-keypad.c`
- Purpose: keypad child driver for the MAX7360 MFD, handling matrix events via regmap and parent-provided interrupt.
- Important symbols/config: firmware parsing via `matrix_keypad_parse_properties()` on `dev->parent`; custom keymap reader `max7360_keypad_build_keymap()` loads `linux,keymap`; hardware init programs debounce and interrupt timing bits.
- Dependencies/integration: depends on parent MFD regmap, IRQ named `"intk"`, Linux wake IRQ helpers, and input open/close toggling `MAX7360_CFG_SLEEP`.
- Risks/study notes: FIFO overflow handling explicitly polls until the overflow marker disappears; property usage is split between child and parent devices, so DT binding shape matters; probe initializes hardware after input registration, which is fine but means partially live input exists if later init fails.
