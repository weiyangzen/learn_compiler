# Research: sources/bpf-next/sound/firewire/fireface/ff-protocol-latter.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireface/ff-protocol-latter.c`
- Purpose: Protocol implementation for later Fireface models (UCX/UFX/802), covering clock decoding, resource/session control, status dumping, and a different MIDI message wire format.
- Important symbols/configuration: `parse_clock_bits()` branches by `unit_version` because UCX and UFX/802 encode sync status differently. `latter_fill_midi_msg()` handles short MIDI messages and SysEx fragmentation using a packed quadlet format.
- Dependencies/integration: Exported through `snd_ff_protocol_latter`; used by generic stream/transaction/hwdep code. Session registers live at `0xffff00000004` and nearby offsets.
- Risks: Several bitfields are documented as partially unidentified. `latter_allocate_resources()` waits for clock/rate change confirmation but does not sleep inside the polling loop shown here, so success relies on transaction latency/hardware timing. SysEx state is maintained per port in shared driver state.
- Study notes: Async incoming MIDI parsing infers byte count from status nybble and packed header nibble; this is protocol-specific and not generic FireWire MIDI.
