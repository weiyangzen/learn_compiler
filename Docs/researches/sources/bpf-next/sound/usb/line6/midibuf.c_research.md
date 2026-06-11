# Research: sources/bpf-next/sound/usb/line6/midibuf.c

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/line6/midibuf.c`
- Purpose: circular-buffer plus MIDI message framing parser for Line 6 control/MIDI traffic.
- Important symbols/configuration: tracks ring positions and running-status state; `line6_midibuf_write()` optionally strips trailing active-sense; `line6_midibuf_read()` reconstructs complete MIDI messages, including repeated running status and RX-side command normalization (`0xb2/0xc2/0xf2` to channel 0 variants); `line6_midibuf_ignore()` drops bytes after overflow/partial handling.
- Dependencies/integration: used by both receive and transmit sides in `midi.c` and message receive path in `driver.c`.
- Risks/study notes: parser behavior depends on `split` mode and can return 0 for incomplete commands; buffer arithmetic is manual and worth unit-focused review around wraparound and running-status replay.
