# Research: sources/bpf-next/drivers/input/touchscreen/hampshire.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/hampshire.c`
- Purpose: serial touchscreen driver for Hampshire 4-byte protocol devices.
- Important symbols: bitfield macros reconstruct X/Y/touch from the 4-byte frame; `hampshire_interrupt()` uses start-byte sync and `hampshire_process_data()` emits events.
- Dependencies/integration: serio RS232 binding via `SERIO_HAMPSHIRE`; input device advertises fixed 0..0x1000 axes.
- Risks/study notes: synchronization is weak beyond the high bit on byte 0; unknown bytes are only debug-logged, not aggressively resynchronized.
