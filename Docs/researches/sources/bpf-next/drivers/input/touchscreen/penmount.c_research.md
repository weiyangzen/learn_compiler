# Research: sources/bpf-next/drivers/input/touchscreen/penmount.c

Source group: `group-002035-f7e73b7adfaf`
Grouped report: `Docs/researches/groups/group-002035-f7e73b7adfaf_research.md`

## `sources/bpf-next/drivers/input/touchscreen/penmount.c`
Purpose: serio driver for multiple PenMount serial protocol families, including single-touch and limited multitouch models. Important symbols/config: `pm_connect()` switches behavior by `serio->id.id`, selecting packet size, parser, coordinate range, and slot count; `pm_checkpacket()` verifies the inverted checksum; `pm_parse_9000/6000/3000/6250()` decode each wire format; `pm_mtevent()` emits slot states plus pointer emulation for MT variants. Dependencies/integration: serio `SERIO_PENMOUNT`, input/MT core, and protocol-specific framing on RS232. Risks/study notes: parsing depends on magic header masks and 6-byte checksums; MT models use per-slot state without pressure/major data; there is no resync logic beyond parser header checks and idx reset on full packet.
