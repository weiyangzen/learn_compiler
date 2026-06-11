# Research: sources/bpf-next/drivers/auxdisplay/panel.c

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/auxdisplay/panel.c`
Purpose: legacy combined parallel-port front-panel driver for both LCD and keypad, with extensive module-parameter-based wiring/profiles. Important symbols are the port-pin conversion machinery (`pin_to_bits`, `lcd_bits`, `bits` bitmap), keypad scan/debounce state machine, multiple keypad profiles, and the embedded HD44780 transport implementations used through `charlcd`/`hd44780_common`.

Dependencies/integration: claims a parport device, optionally registers `/dev/lcd` via `charlcd_register()` and `/dev/keypad` via `misc_register()`, and uses a timer for keypad polling and LCD backlight poke behavior. Risks/study notes: this file is highly stateful, singleton-oriented, and explicitly calls its init/deinit “dirty”; profile/module-param precedence and parallel-port electrical inversion rules are the main things to trace.
