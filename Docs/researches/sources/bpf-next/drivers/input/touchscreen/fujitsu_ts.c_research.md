# Research: sources/bpf-next/drivers/input/touchscreen/fujitsu_ts.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/fujitsu_ts.c`
- Purpose: simple serio/RS232 driver for 5-byte Fujitsu touchscreen frames.
- Important symbols: `fujitsu_interrupt()` uses bit 7 framing rules, reconstructs 14-bit-ish coordinates from paired 7-bit bytes, and maps first-byte status bits to BTN_TOUCH.
- Configuration/dependencies: depends on serio protocol `SERIO_FUJITSU`; exposes ABS_X/ABS_Y with fixed 0..4096 ranges.
- Integration role: `connect()` allocates state, opens serio, and registers input device; disconnect unregisters and frees classic non-devm resources.
- Risks/study notes: parser is intentionally minimal, with no checksum or calibration handling; calibration-mode and “no coordinate correction” bits documented in comments are ignored by runtime logic.
