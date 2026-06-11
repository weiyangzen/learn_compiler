# Research: sources/bpf-next/drivers/input/misc/pcf8574_keypad.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/pcf8574_keypad.c`
- Purpose: I2C keypad driver for up to 16 keys connected through a PCF8574 I/O expander, decoding matrix position from two nibble reads.
- Important symbols/config: Static keycode table `pcf8574_kp_btncode[]`, `struct kp_data`, `read_state()` which writes row masks and reads back column data, and simple threaded IRQ handler comparing `laststate` to current state.
- Dependencies: SMBus byte ops, threaded IRQ, input core, I2C driver core.
- Integration role: `probe()` verifies the expander responds, allocates state/input device, populates the keymap, snapshots initial state, requests a low-level threaded IRQ, and registers the input device. IRQ handler reports press/release transitions based on changed decoded state.
- Risks: `read_state()` assumes exactly one active row and column and derives the key index by counting shifts; ambiguous/multiple-key presses are not handled. Return values from SMBus reads/writes are not checked in `read_state()`, so bus errors can look like bogus key indices.
- Study notes: The key decoding is compact but device-specific: one write/read for rows, one for columns, then map the intersection to 1..16.
