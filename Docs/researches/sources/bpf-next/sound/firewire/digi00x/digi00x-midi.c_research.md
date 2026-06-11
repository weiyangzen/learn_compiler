# Research: sources/bpf-next/sound/firewire/digi00x/digi00x-midi.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/digi00x/digi00x-midi.c`
Purpose: ALSA rawmidi frontend for Digi00x physical and console MIDI ports.

Important symbols/configuration: `midi_open/close`, trigger functions mapping ALSA devices/substreams to DOT ports, `add_substream_pair()`, and `snd_dg00x_create_midi_devices()`. Dependencies/integration: uses `amdtp_dot_midi_trigger()` on the custom DOT streams and shares duplex reservation/start with the rest of the driver. Risks/study notes: visible naming logic appears inverted in `add_substream_pair()` (`!is_console` uses `"%s control"`), worth verifying against intended device labeling.
