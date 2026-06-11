# Research: sources/binutils-gdb/sim/mn10300/dv-mn103ser.c

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mn10300/dv-mn103ser.c`
MN103002 serial device model for serial ports 0-2, with memory-mapped control/status/buffer registers and host I/O bridging.

Important symbols/configuration:
- `struct mn103ser` stores one register block, three serial channels, `SC2TIM`, and a selectable input reader
- `mn103ser_finish` chooses `sim_io_poll_read` vs `sim_io_read` based on `poll?`
- `do_polling_event` polls either `dv_sockser` or stdin, sets `RRDY`, updates RXB, and signals receive interrupt ports
- Register handlers cover `SCxCTR`, `SCxICR`, `SCxTXB`, `SCxRXB`, `SCxSTR`, `SC2TIM`

Dependencies/integration:
- Integrates with `dv_sockser` for socket-backed serial I/O, otherwise host stdio
- Emits named receive/transmit interrupt events for the MN10300 interrupt controller

Risks:
- Device behavior is simplified to single-byte buffers and polling
- Status/interrupt semantics are only partially modeled; some control bits are treated as read-only masks without deeper behavior
- Read of RXB clears `RRDY`, so consumer timing matters

Study notes:
- The real host I/O bridge is in `write_txb`, `read_status_reg`, and `do_polling_event`
- Good companion file to `dv-mn103int.c` because serial receive/transmit events feed interrupt groups
