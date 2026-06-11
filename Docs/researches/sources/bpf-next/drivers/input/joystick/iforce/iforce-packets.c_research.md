# Research: sources/bpf-next/drivers/input/joystick/iforce/iforce-packets.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/iforce/iforce-packets.c`
- Purpose: packet TX queueing and RX decoding for the I-Force protocol.
- Important symbols/config: `iforce_send_packet()` appends framed commands into a circular transmit buffer and kicks transport `xmit`; `iforce_process_packet()` decodes packet IDs `0x01`, `0x02`, `0x03`; `mark_core_as_ready()` clears the “update in progress” state when the device acknowledges modifier addresses.
- Dependencies/integration: shared by both transports; uses `iforce_xport_ops`, circular buffer macros, and device-specific button/hat tables from `iforce->type`.
- Risks/study notes: transmit queue returns `-1` on buffer exhaustion rather than a standard errno; second-hat decoding reuses leftover button bits and is implicit; status packet handling both reports `BTN_DEAD` and tracks FF status transitions.
