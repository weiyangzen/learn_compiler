# Research: sources/bpf-next/drivers/input/mouse/sermouse.c

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/sermouse.c`
Purpose: generic serial mouse driver for multiple RS232 protocols (Mouse Systems, Sun, Microsoft, Logitech M+/MZ variants) with per-byte stream parsing and inferred capabilities from serio IDs. Important symbols are `struct sermouse`, `sermouse_process_msc()`, `sermouse_process_ms()`, `sermouse_interrupt()`, and serio connect/disconnect routines. Dependencies are serio RS232 IDs, input core, and timing via `jiffies` to reset packet assembly after gaps. Integration role: standalone serio driver separate from `psmouse`, matching several serial protocols via `sermouse_serio_ids[]` and exposing buttons/wheels according to `serio->id.extra`. Risks/study notes: decoding includes heuristics and prediction, comments admit ugly middle-button guessing for 3-button Microsoft protocol, and some MZ++ packets are only partially decoded.
