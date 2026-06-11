# Research: sources/bpf-next/sound/usb/line6/midi.c

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/line6/midi.c`
- Purpose: RawMIDI bridge for Line 6 devices that expose control traffic as MIDI-like USB messages.
- Important symbols/configuration: `line6_midi_receive()` forwards incoming bytes to ALSA; `line6_midi_transmit()` moves bytes from ALSA to internal buffer and then to async USB URBs; `send_midi_async()` allocates/submits interrupt URBs; rawmidi input/output ops wire open/trigger/drain behavior.
- Dependencies/integration: built on `usb_line6`, `snd_line6_midi`, and the `midibuf` ring/parser helpers; initialized by `line6_init_midi()`.
- Risks/study notes: transmit pipeline is serialized by `line6midi->lock` and `num_active_send_urbs`; completion path wakes drain waiters only when active send count reaches zero.
