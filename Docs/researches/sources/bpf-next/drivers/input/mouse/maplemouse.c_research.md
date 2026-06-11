# Research: sources/bpf-next/drivers/input/mouse/maplemouse.c

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/maplemouse.c`
Purpose: Dreamcast Maple bus mouse driver that polls controller state through Maple callbacks and reports relative mouse events. Important symbols are `struct dc_mouse`, `dc_mouse_callback()`, open/close hooks that arm `maple_getcond_callback()`, and the Maple driver registration. Dependencies are Maple bus APIs and the input subsystem; the callback decodes fixed offsets in the reply buffer for buttons and X/Y/Z deltas. Integration role: standalone non-PS/2 input driver for Dreamcast hardware. Risks/study notes: the code uses direct casts from buffer offsets to `unsigned short *`, so alignment/endianness assumptions are embedded here; button decoding uses bitwise negation of a status byte and magic masks.
