# Research: sources/bpf-next/sound/core/seq/seq_midi_event.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_midi_event.c`
- Purpose: byte-stream <-> sequencer-event codec for legacy MIDI messages, including running status, system messages, SysEx, 14-bit controls, and RPN/NRPN expansion.
- Important symbols: `snd_midi_event_new()/free()`, `snd_midi_event_encode_byte()`, `snd_midi_event_decode()`, `snd_midi_event_reset_encode()/reset_decode()`, `snd_midi_event_no_status()`, `status_event[]`, `extra_event[]`.
- Dependencies: `sound/seq_midi_event.h`, sequencer variable-event expansion, ALSA MIDI constants from `asoundef.h`, spinlocks for parser state.
- Integration role: used by rawmidi-facing code (`seq_midi.c`, `seq_virmidi.c`) to translate between byte streams and `snd_seq_event` packets.
- Risks/study notes: SysEx encode returns `ev->data.ext.ptr = dev->buf`, so consumers must treat the pointer as parser-owned scratch storage and copy/consume promptly; unsupported event types return `-ENOENT`; real-time messages bypass the main parser state and are emitted immediately.
