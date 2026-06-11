# Research: sources/bpf-next/sound/core/seq/seq_ump_convert.h

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_ump_convert.h`
- Purpose: declarations for UMP/legacy sequencer event conversion helpers.
- Important symbols: `snd_seq_deliver_from_ump()`, `snd_seq_deliver_to_ump()`, `snd_seq_ump_group_port()`.
- Dependencies: `seq_clientmgr.h` and `seq_ports.h`.
- Integration role: small interface boundary used by sequencer dispatch code to route events into or out of UMP-aware clients.
- Risks/study notes: the header exposes delivery-oriented APIs rather than pure conversion APIs, reflecting that conversion is tightly coupled to destination client/port capabilities and filters.
