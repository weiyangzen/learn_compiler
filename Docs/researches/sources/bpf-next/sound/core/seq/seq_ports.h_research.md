# Research: sources/bpf-next/sound/core/seq/seq_ports.h

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_ports.h`
- Purpose: internal port/subscriber structure definitions and public helpers for sequencer port management.
- Important symbols: `struct snd_seq_subscribers`, `struct snd_seq_port_subs_info`, `struct snd_seq_client_port`, `snd_seq_port_unlock`, `DEFINE_FREE(snd_seq_port, ...)`, connect/disconnect/query prototypes.
- Dependencies: sequencer kernel API, UMP conversion state (`sound/ump_convert.h`), and internal locking helpers from `seq_lock.h`.
- Integration role: shared contract between port management, client manager, dispatch paths, and UMP conversion.
- Risks/study notes: `snd_seq_client_port` mixes legacy port metadata, subscription state, and optional MIDI 2.0 per-channel conversion state (`midi2_bank[16]` under `CONFIG_SND_SEQ_UMP`), so it is more than a simple namespace object.
