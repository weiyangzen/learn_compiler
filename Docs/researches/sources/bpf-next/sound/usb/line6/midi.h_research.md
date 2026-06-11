# Research: sources/bpf-next/sound/usb/line6/midi.h

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/line6/midi.h`
- Purpose: declarations and state struct for the Line 6 MIDI subsystem.
- Important symbols/configuration: `struct snd_line6_midi` holds substream pointers, active-send count, spinlock, wait queue, and in/out `midi_buffer`s; exports `line6_init_midi()` and `line6_midi_receive()`.
- Dependencies/integration: shared between the Line 6 driver core and MIDI implementation.
- Risks/study notes: ownership of `substream_receive`/`substream_transmit` is driven by ALSA trigger/open paths, not reference-counted.
