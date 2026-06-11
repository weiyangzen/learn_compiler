# Research: sources/bpf-next/sound/core/seq/seq_system.h

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_system.h`
- Purpose: declarations and convenience macros for the internal sequencer system client.
- Important symbols: `snd_seq_system_broadcast()`, `snd_seq_system_notify()`, `snd_seq_system_ump_notify()`, and the `snd_seq_system_client_ev_*` macros for client/port lifecycle events.
- Dependencies: `sound/seq_kernel.h`.
- Integration role: lightweight API layer used by port, queue, and UMP code to emit system notifications without open-coding the event types.
- Risks/study notes: `snd_seq_system_ump_notify()` intentionally reuses the same broadcast helper because `snd_seq_ev_ump_notify` is layout-compatible with `snd_seq_addr`.
