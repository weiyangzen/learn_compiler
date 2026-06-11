# Research: sources/bpf-next/drivers/input/touchscreen/mtouch.c

Source group: `group-002035-f7e73b7adfaf`
Grouped report: `Docs/researches/groups/group-002035-f7e73b7adfaf_research.md`

## `sources/bpf-next/drivers/input/touchscreen/mtouch.c`
Purpose: serio/RS232 driver for 3M MicroTouch “Format Tablet” serial protocol. Important symbols/config: `mtouch_interrupt()` accumulates bytes and branches by first-byte framing into tablet packets or generic responses; `mtouch_process_format_tablet()` consumes fixed 5-byte packets and reports inverted Y; response packets are only framed and discarded, with a FIXME. Dependencies/integration: serio subsystem, `SERIO_MICROTOUCH` match, and simple single-touch input registration. Risks/study notes: response handling is intentionally incomplete; logging still uses raw `printk`; packet synchronization is minimal, so noise or framing loss only resets on length/end-marker heuristics.
