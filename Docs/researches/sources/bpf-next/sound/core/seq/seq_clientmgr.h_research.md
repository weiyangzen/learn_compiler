# Research: sources/bpf-next/sound/core/seq/seq_clientmgr.h

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/seq_clientmgr.h`
- Purpose: shared client-manager types and exported helpers.
- Important symbols: `struct snd_seq_client`, embedded user/kernel substructures, usage stats, reference helpers `snd_seq_client_ref/unref`, UMP predicates, and exported internal APIs for kernel clients.
- Integration role: used across sequencer core and helper modules to access client state, pools, FIFO, and delivery helpers.
- Risks: bitfield/state growth on `snd_seq_client` makes this a high-coupling header; many modules depend on layout details.
- Study notes: `group_filter` uses UMP-group bitmasks; `ump_info` is an optional per-client side table for UMP metadata.
