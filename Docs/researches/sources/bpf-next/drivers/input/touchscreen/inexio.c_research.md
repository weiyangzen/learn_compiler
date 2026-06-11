# Research: sources/bpf-next/drivers/input/touchscreen/inexio.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/inexio.c`
- Purpose: legacy serio driver for iNexio serial touchscreens.
- Important symbols: 5-byte frame parser with start-byte sync, macros reconstructing 14-bit X/Y, and standard serio connect/disconnect plumbing.
- Dependencies/integration: RS232 serio protocol `SERIO_INEXIO`; fixed axis range 0..0x3fff; no PM/firmware/configuration interfaces.
- Risks/study notes: unsynchronized bytes are only kernel-debug printed; parser is simple and assumes packet alignment from the top bit of byte 0.
