# Research: sources/bpf-next/sound/core/seq/seq_ump_convert.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_ump_convert.c`
- Purpose: bidirectional conversion between legacy ALSA sequencer events and UMP packets, including MIDI 1.0/MIDI 2.0 channel voice translation, system messages, bank/RPN/NRPN state tracking, SysEx7 packetization, and group filtering.
- Important symbols: scalar up/down-conversion helpers, `snd_seq_deliver_from_ump()`, `snd_seq_deliver_to_ump()`, `snd_seq_ump_group_port()`, `cvt_ump_*` and `*_ev_to_ump_*` families, per-port `midi2_bank` state usage.
- Dependencies: `sound/ump.h`, `sound/ump_msg.h`, sequencer client/port internals, and `__snd_seq_deliver_single_event()` dispatch hooks.
- Integration role: compatibility layer between UMP-native endpoints/clients and legacy sequencer clients, including on-the-fly MIDI 1 <-> MIDI 2 adaptation when destination capabilities differ.
- Risks/study notes: unsupported message types are typically dropped silently (`return 0`); SysEx conversion is chunked carefully because UMP SysEx7 carries only 6 data bytes per packet; bank select and RPN/NRPN assembly rely on mutable per-channel state in destination ports, so ordering matters.
