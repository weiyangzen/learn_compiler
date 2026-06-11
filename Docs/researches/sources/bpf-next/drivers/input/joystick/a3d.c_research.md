# Research: sources/bpf-next/drivers/input/joystick/a3d.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/joystick/a3d.c`
- Purpose: gameport protocol driver for FP-Gaming Assassin 3D / MadCatz Panther family devices.
- Important symbols: `struct a3d`, packet reader `a3d_read_packet()`, checksum `a3d_csum()`, decoder `a3d_read()`, poll loop `a3d_poll()`, optional secondary cooked ADC gameport, `a3d_connect()/disconnect()`.
- Dependencies: generic gameport bus, input core, polling via `gameport_set_poll_handler()` and `gameport_start_polling()`.
- Integration role: binds to a raw gameport, decodes proprietary serial-like packets into input events, and for non-PXL variants also exports a cooked child gameport representing analog axes/buttons.
- Risks/study notes: packet timing constants and checksum validation are critical; one driver exposes both input events and a child gameport depending on detected mode; good study path is `a3d_connect()` then `a3d_read()` for each mode.
