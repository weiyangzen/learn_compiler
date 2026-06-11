# Research: sources/bpf-next/sound/firewire/fireworks/fireworks_midi.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireworks/fireworks_midi.c`
- Purpose: ALSA rawmidi binding for Fireworks devices using AMDTP AM824 embedded MIDI.
- Important symbols/configuration: `midi_open()` grabs the stream lock, reserves duplex resources with rate 0, increments `substreams_counter`, and starts the stream immediately. Trigger functions attach substreams to `amdtp_am824_midi_trigger()`.
- Dependencies/integration: Uses the same duplex stream engine as PCM, so opening MIDI alone can start isochronous streaming.
- Risks: MIDI open/close manipulates the same `substreams_counter` as PCM; correctness depends on consistent counting across all client types.
- Study notes: Channel counts for MIDI come from hwinfo-discovered `midi_in_ports` / `midi_out_ports`, not static tables.
