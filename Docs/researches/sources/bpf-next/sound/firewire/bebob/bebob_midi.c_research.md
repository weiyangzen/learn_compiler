# Research: sources/bpf-next/sound/firewire/bebob/bebob_midi.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/bebob/bebob_midi.c`
Purpose: ALSA rawmidi frontend for BeBoB MIDI-over-AM824.

Important symbols/configuration: `midi_open/close`, capture/playback triggers calling `amdtp_am824_midi_trigger()`, and `snd_bebob_create_midi_devices()`. Dependencies/integration: reuses duplex stream reservation/start logic, increments shared `substreams_counter`, and binds MIDI ports to `tx_stream`/`rx_stream`. Risks/study notes: MIDI lifetime is coupled to duplex stream lifetime; stream lock release on error paths is important to avoid wedging userspace.
