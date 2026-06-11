# Research: sources/bpf-next/drivers/input/touchscreen/tsc40.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/tsc40.c`
- Purpose: serio/RS232 driver for TSC-40-compatible serial touchscreens, also noted as compatible with TSC-10 and TSC-25.
- Important symbols: fixed `PACKET_LENGTH` of 5 bytes, `tsc_interrupt()` state machine for packet sync/validation, and `tsc_process_data()` extracting 10-bit X/Y from split fields.
- Dependencies: serio core and standard input reporting.
- Integration role: exposes one input device with `BTN_TOUCH`, `ABS_X`, and `ABS_Y`; connect/open comes through `serio_open()`, disconnect unregisters input and closes serio.
- Risks/study notes: protocol handling is minimal and packet-loss recovery is just index reset; there is no pressure, multitouch, or explicit debounce.
