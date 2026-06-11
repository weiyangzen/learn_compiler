# Research: sources/bpf-next/include/sound/rawmidi.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/rawmidi.h`
- Core ALSA raw MIDI API and data model.
- Important symbols: `snd_rawmidi`, `snd_rawmidi_substream`, runtime and ops structs, kernel read/write/open helpers, receive/transmit helpers, and device-tie helper.
- Dependencies: ALSA info/proc infrastructure, IRQ/waitqueue/workqueue/device core, optional sequencer.
- Integration role: generic MIDI byte-stream layer used by UART devices, synth frontends, and sequencer bridging.
- Risks/study notes: input/output buffering, event deferral work, and append/open/use counts are concurrency-sensitive; UMP-related fields (`align`, `inactive`) hint at mixed legacy/new framing modes.
