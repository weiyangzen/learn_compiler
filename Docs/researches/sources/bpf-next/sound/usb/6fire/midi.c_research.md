# Research: sources/bpf-next/sound/usb/6fire/midi.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/6fire/midi.c`
- Purpose: rawmidi implementation for the 6Fire device over the comm endpoint.
- Important symbols: `usb6fire_midi_out_trigger()` primes transmit URBs from ALSA rawmidi; `usb6fire_midi_out_handler()` continues draining queued output; `usb6fire_midi_in_received()` is the callback invoked by `comm.c`; `snd_rawmidi_new()` creates one duplex port.
- Dependencies/config: depends on `comm_runtime->init_urb()` for out URB setup and on `comm` receive path for input delivery.
- Integration role: provides ALSA MIDI endpoints and binds device protocol to ALSA rawmidi semantics.
- Risks: `midi_out_drain()` busy-waits with sleeps up to ~1s; `rt->out` is used as transmit-active flag, so concurrent trigger/close paths depend on spinlock discipline; no explicit port multiplexing support.
- Study notes: transmit packets reserve the first four bytes for device framing (`0x80`, size, zero, serial).
