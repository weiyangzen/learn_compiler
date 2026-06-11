# Research: sources/bpf-next/sound/usb/caiaq/midi.h

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/caiaq/midi.h`
- Purpose: caiaq MIDI subsystem declarations.
- Important symbols: `snd_usb_caiaq_midi_init()`, `snd_usb_caiaq_midi_handle_input()`, `snd_usb_caiaq_midi_output_done()`.
- Dependencies/config: relies on `struct snd_usb_caiaqdev`.
- Integration role: public entrypoints from `device.c` and EP1 callbacks.
- Risks: none visible.
- Study notes: output completion callback is wired during card init, not MIDI init.
