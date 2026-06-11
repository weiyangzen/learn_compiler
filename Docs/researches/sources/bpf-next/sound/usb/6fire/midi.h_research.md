# Research: sources/bpf-next/sound/usb/6fire/midi.h

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/6fire/midi.h`
- Purpose: MIDI runtime declaration for the 6Fire driver.
- Important symbols: `struct midi_runtime` with ALSA instance, current in/out substreams, locks, outbound URB/buffer, serial counter, and `in_received` callback.
- Dependencies/config: includes `common.h`.
- Integration role: shared state between `midi.c`, `comm.c`, and chip teardown.
- Risks: fields `in_active` and `buffer_offset` are present but unused in visible code.
- Study notes: outbound URB is embedded, mirroring the comm receiver pattern.
