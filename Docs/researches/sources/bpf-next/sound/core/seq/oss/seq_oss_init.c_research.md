# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_init.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_init.c`
- Purpose: creates the OSS emulation’s kernel sequencer client, per-open session objects, ports, queues, and timers.
- Important symbols: module param `maxqlen`; global `system_client/system_port`; async port discovery work `async_lookup_work`; `snd_seq_oss_create_client/delete_client`; per-open lifecycle `snd_seq_oss_open/release/reset`.
- Dependencies/integration: subscribes to the ALSA system announce port, triggers MIDI port discovery via `snd_seq_oss_midi_lookup_ports`, and builds per-open port/queue/readq/writeq/timer stacks.
- Risks: `client_table` is indexed by first free hole, but proc reporting later iterates `0..num_clients-1`, so sparse occupancy can misreport live clients after churn. Error cleanup in `snd_seq_oss_open()` frees helpers but leaves the initial `dp` object to `delete_port()` only when `port < 0`.
- Study notes: `create_port()` installs `snd_seq_oss_event_input` as the ALSA callback; queue ownership is the shared OSS system client, not a new ALSA client per open.
