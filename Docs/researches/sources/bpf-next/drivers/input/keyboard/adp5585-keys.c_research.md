# Research: sources/bpf-next/drivers/input/keyboard/adp5585-keys.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/keyboard/adp5585-keys.c`
- Purpose: keypad driver for ADP5585/ADP5589 devices, implemented as a platform child of the ADP5585 MFD.
- Important symbols: `struct adp5585_kpad_chip` describes per-chip row/col/event ranges; `adp5585_keys_parse_fw()` parses `"adi,keypad-pins"` and builds a matrix keymap; `adp5585_keys_ev_handle()` converts notifier events into matrix key presses/releases.
- Configuration/protocol: firmware chooses the actual row/column pins, and optional unlock/reset special-event arrays from the parent MFD state are validated against that selection. Sparse physical pin selections are allowed, so the logical matrix can contain holes.
- Dependencies/integration: uses `matrix_keypad_build_keymap()`, `blocking_notifier_chain_register()`, and parent `struct adp5585_dev` state including `regmap`, `regs`, `pin_usage`, and special-event arrays.
- Risks: row/column shape is inferred from the highest enabled pin, so sparse pin sets can create unintuitive logical coordinates; shared `pin_usage` must remain coherent across sibling functions.
- Study notes: the main design is “firmware pin mask + notifier events” rather than direct IRQ handling inside the driver.
