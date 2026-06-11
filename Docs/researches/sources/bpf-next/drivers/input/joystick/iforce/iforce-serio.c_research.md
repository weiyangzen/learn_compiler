# Research: sources/bpf-next/drivers/input/joystick/iforce/iforce-serio.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/iforce/iforce-serio.c`
- Purpose: RS232 transport for I-Force devices over the serio layer.
- Important symbols/config: `struct iforce_serio` wraps `struct iforce` plus parser state; `iforce_serio_xmit()` serializes queued packets with `0x2b` framing and checksum; `iforce_serio_irq()` reconstructs inbound packets and either satisfies a pending query response or forwards data to `iforce_process_packet()`.
- Dependencies/integration: plugs into serio with `SERIO_IFORCE`, supplies `iforce_xport_ops`, then calls `iforce_init_device()`.
- Risks/study notes: parser never visibly validates the final checksum byte; write path assumes synchronous `serio_write()` progress and manages reentry with `IFORCE_XMIT_RUNNING/AGAIN`; `stop_io()` is a TODO.
