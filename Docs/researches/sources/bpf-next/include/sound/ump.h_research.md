# Research: sources/bpf-next/include/sound/ump.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/ump.h`
Purpose: ALSA Universal MIDI Packet endpoint/block/core API and protocol helpers. Key pieces are `snd_ump_endpoint`, `snd_ump_group`, `snd_ump_block`, driver/sequencer ops tables, endpoint/block constructor and receive/transmit APIs, UMP message/stream enums, and many inline bit-extraction helpers; depends on rawmidi and optional legacy/sequencer configs. Risks: this is a cross-subsystem bridge spanning raw UMP, legacy MIDI emulation, and sequencer integration, so state transitions around stream parsing/protocol switching are a prime study area.
