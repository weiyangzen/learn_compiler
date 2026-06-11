# Research: sources/bpf-next/drivers/input/keyboard/max7359_keypad.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/max7359_keypad.c`
- Purpose: MAX7359 I2C key switch controller driver for an 8×8 matrix.
- Important symbols/config: one-byte FIFO event decode in threaded IRQ (`row`, `col`, `release` from `MAX7359_REG_KEYFIFO`); power behavior via `max7359_take_catnap()` and `max7359_fall_deepsleep()`; `max7359_initialize()` enables release/wakeup reporting.
- Dependencies/integration: expects platform keymap data, I2C SMBus access, threaded low-level IRQ, matrix keypad helper, and uses input open/close to change autosleep depth.
- Risks/study notes: device detection is weak and only checks initial FIFO read succeeds; IRQ thread processes a single FIFO entry per interrupt, so burst behavior relies on hardware reasserting IRQ until drained.
