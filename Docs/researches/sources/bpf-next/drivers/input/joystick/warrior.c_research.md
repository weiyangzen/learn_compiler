# Research: sources/bpf-next/drivers/input/joystick/warrior.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/joystick/warrior.c`
- Purpose: serio/input driver for the Logitech WingMan Warrior.
- Important symbols: `warrior_lengths[]` maps packet subtype to length; `warrior_interrupt()` resynchronizes on bytes with bit 7 set; `warrior_process_packet()` handles button, XY, and throttle/spinner/hat packets.
- Configuration/protocol: packets are typed by the high nibble of the first byte; spinner is exposed as `REL_DIAL`, while hat directions are mapped to `ABS_HAT0X/Y`.
- Dependencies/integration: `serio` transport; one input device with `EV_KEY`, `EV_REL`, and `EV_ABS`.
- Risks: parser ignores unknown packet types by giving them length 0; correctness depends on the subtype-length table staying aligned with device protocol.
- Study notes: this is a compact example of multi-packet-state decoding, where no single packet contains the full controller state.
