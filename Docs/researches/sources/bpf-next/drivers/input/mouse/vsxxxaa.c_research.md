# Research: sources/bpf-next/drivers/input/mouse/vsxxxaa.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/mouse/vsxxxaa.c`
- Purpose: serio/RS232 driver for DEC VSXXX-AA/GA mice and VSXXX-AB tablets, including hotplug/self-test parsing and mixed relative/absolute packet handling.
- Important symbols/config: packet classifiers (`VSXXXAA_PACKET_*`), buffer management (`vsxxxaa_queue_byte()`, `vsxxxaa_drop_bytes()`), handlers for REL/ABS/POR packets, and serio lifecycle `vsxxxaa_connect()/disconnect()/interrupt()`.
- Dependencies/integration/risk: depends on serio, input core, and an internal packet buffer/parser; integrates as a standalone `serio_driver` that learns device type from POR packets and then forces standard streaming mode by writing ASCII commands; risk areas are stream resynchronization, noisy error logging on malformed data, fixed small buffer sizing, and mixed support for mouse/tablet semantics in one parser.
