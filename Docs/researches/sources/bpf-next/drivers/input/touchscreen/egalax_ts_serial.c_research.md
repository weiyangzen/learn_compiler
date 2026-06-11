# Research: sources/bpf-next/drivers/input/touchscreen/egalax_ts_serial.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/egalax_ts_serial.c`
- Purpose: serio/RS232 driver for EETI eGalax serial protocol with 5- or 6-byte packets depending on pressure bit.
- Important symbols: `egalax_interrupt()` treats bit 7 of first byte as framing, chooses packet length from pressure bit, and calls `egalax_process_data()` to reconstruct coordinates at variable resolution.
- Configuration/dependencies: depends on serio protocol `SERIO_EGALAX`; input device exposes only ABS_X/ABS_Y plus BTN_TOUCH.
- Integration role: `connect()` allocates state, opens serio, and registers the input device; all runtime work is in the interrupt parser.
- Risks/study notes: pressure-bearing 6-byte packets are accepted for length purposes but pressure itself is ignored; resynchronization is simple and drops the entire partial frame on unexpected high bit placement.
