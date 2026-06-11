# Research: sources/bpf-next/drivers/input/joystick/spaceball.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/joystick/spaceball.c`
- Purpose: serio/input driver for SpaceTec SpaceBall 2003/3003/4000 FLX devices.
- Important symbols: `struct spaceball`, `spaceball_interrupt()` for packet framing and escape handling, and `spaceball_process_packet()` for decoding axis/button/error packets.
- Configuration/protocol: packets are CR-terminated (`0x0d`), use `^` escaping for control characters, and have fixed packet-type formats (`'D'`, `'K'`, `'.'`, `'E'`, `'?'`). Axis values are signed big-endian 16-bit and decoded with `get_unaligned_be16()`.
- Dependencies/integration: built on `serio`; registers one `input_dev` with six absolute axes and device-specific button sets based on `serio->id.id`.
- Risks: framing is entirely stream-based, so dropped bytes can poison a packet until the next terminator; oversized packets are silently truncated at `SPACEBALL_MAX_LENGTH`; error logging uses raw packet content with minimal validation.
- Study notes: the `switch (id)` in `spaceball_connect()` shows how capabilities vary by model; the escape-state machine in `spaceball_interrupt()` is the key to understanding on-wire format handling.
