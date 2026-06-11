# Research: sources/bpf-next/sound/firewire/motu/motu-midi.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/motu/motu-midi.c`
- Purpose: ALSA rawmidi front-end for MOTU devices using the MOTU AMDTP MIDI path.
- Important symbols/configuration: MIDI open reserves/starts duplex streaming like Fireworks. Trigger handlers attach ALSA substreams to `amdtp_motu_midi_trigger()` for RX/TX directions. This implementation creates exactly one input and one output port.
- Dependencies/integration: Uses `snd_motu_stream_*()` and the `amdtp_motu` transport’s embedded MIDI support.
- Risks: Like other families, MIDI and PCM share one `substreams_counter`, so mixed-client lifetime bugs would surface here too. Port count is hardcoded to `1,1` in this file.
- Study notes: Simple wrapper; the interesting logic lives in `amdtp-motu.c` rather than here.
