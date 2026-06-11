# Research: sources/bpf-next/sound/firewire/fireface/ff-protocol-former.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireface/ff-protocol-former.c`
- Purpose: Hardware protocol implementation for older Fireface models (FF800/FF400): clock parsing, resource/session control, status dumping, and async MIDI message handling.
- Important symbols/configuration: `parse_clock_bits()` decodes older register format. Separate FF800/FF400 address maps and session/resource logic are implemented (`FF800_*`, `FF400_*`). `former_fill_midi_msg()` packs outgoing MIDI bytes into little-endian quadlets.
- Dependencies/integration: Plugged into `struct snd_ff_protocol` as `snd_ff_protocol_ff800` and `snd_ff_protocol_ff400`. Uses `snd_fw_transaction()`, `fw_iso_resources_*()`, and Fireface stream state.
- Risks: Heavy dependence on magic registers and undocumented bitfields; many comments explicitly note unknown or makeshift behavior. FF800 resource allocation uses a device-returned TX isoc channel without marking `allocated`, so lifetime is asymmetric by design.
- Study notes: FF400 includes a custom message parser/queue for signal-level events delivered to hwdep. This file is the main place where model quirks are encoded.
