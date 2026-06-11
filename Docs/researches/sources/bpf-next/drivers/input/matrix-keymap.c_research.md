# Research: sources/bpf-next/drivers/input/matrix-keymap.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/matrix-keymap.c`
Shared helper library used by many matrix-keypad drivers in this subset. `matrix_keypad_parse_properties()` reads `keypad,num-rows` and `keypad,num-columns`, while `matrix_keypad_build_keymap()` allocates/fills the expanded scan-code array either from platform `matrix_keymap_data` or from a firmware `linux,keymap` property validated by `matrix_keypad_parse_keymap()`. Integration role is central: it standardizes keymap allocation, EV_KEY setup, and `KEY_RESERVED` cleanup across the platform/I2C keypad drivers shown here.
