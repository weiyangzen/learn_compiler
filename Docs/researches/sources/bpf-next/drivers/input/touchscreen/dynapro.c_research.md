# Research: sources/bpf-next/drivers/input/touchscreen/dynapro.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/dynapro.c`
- Purpose: serio/RS232 driver for Dynapro 3-byte touchscreen packets.
- Important symbols: packet macros decode 10-bit X/Y and touch bit from `data[0..2]`; `dynapro_interrupt()` uses high bit on byte 0 for framing; `dynapro_process_data()` reports ABS and BTN_TOUCH after every full frame.
- Configuration/dependencies: depends on serio protocol `SERIO_DYNAPRO`; uses classic non-devm serio/input allocation and teardown.
- Integration role: `connect()` opens the serio port, registers an input device with fixed 10-bit ranges, and thereafter only the interrupt path feeds events.
- Risks/study notes: synchronization is minimal: any non-start byte at frame start just logs and waits; no checksum or escape handling exists, so serial noise can distort single packets.
