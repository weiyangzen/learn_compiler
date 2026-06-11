# Research: sources/bpf-next/include/linux/input/mt.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/input/mt.h`
Purpose: multitouch helper library interface for input drivers.  
Important symbols: MT flags, `struct input_mt_slot`, `struct input_mt`, slot value helpers, slot activity checks, slot initialization/destruction, reporting helpers, slot assignment/tracking, and pointer emulation helpers.  
Dependencies/integration: layered on top of the input core for touchscreen/touchpad drivers.  
Risks/study notes: tracking semantics depend on whether drivers opt into in-kernel tracking (`INPUT_MT_TRACK`) or manage IDs themselves; slot/frame usage is stateful and easy to misuse.
