# Research: sources/bpf-next/sound/usb/line6/midibuf.h

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/line6/midibuf.h`
- Purpose: public declarations for the Line 6 MIDI buffer/parser helper.
- Important symbols/configuration: read-mode constants `LINE6_MIDIBUF_READ_TX` / `_RX`; `struct midi_buffer` state layout; APIs for init/reset/read/write/ignore/destroy and free/used byte counts.
- Dependencies/integration: included by `midi.c` and `driver.h`.
- Risks/study notes: this is a low-level utility; callers are responsible for locking.
