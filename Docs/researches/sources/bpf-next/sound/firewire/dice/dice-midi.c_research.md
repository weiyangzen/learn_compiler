# Research: sources/bpf-next/sound/firewire/dice/dice-midi.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-midi.c`
Purpose: ALSA rawmidi frontend for DICE MIDI-over-AM824.

Important symbols/configuration: `midi_open/close`, trigger callbacks using first tx/rx stream only, MIDI port count aggregation across streams, and `snd_dice_create_midi()`. Dependencies/integration: shares duplex reservation/start with PCM, and assumes MIDI data lives on stream index 0 as noted in `dice.h`. Risks/study notes: max-per-stream port aggregation means ALSA exposes the maximum seen across modes/streams, not a per-mode dynamic count.
