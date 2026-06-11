# Research: sources/bpf-next/sound/core/seq/seq_dummy.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/seq_dummy.c`
- Purpose: simple “MIDI through” kernel client for the sequencer, optionally duplex and optionally UMP-aware.
- Important symbols/config: module params `ports`, `duplex`, and optional `ump`; callback `dummy_input`; port factory `create_port`; lifecycle `register_client/delete_client`.
- Dependencies/integration: creates a kernel sequencer client with static client ID `SNDRV_SEQ_CLIENT_DUMMY`, then ports that immediately redispatch incoming events to subscribers.
- Risks: if port creation fails mid-loop, cleanup is coarse (`snd_seq_delete_kernel_client(my_client)`), relying on client teardown to remove already-created ports. UMP mode changes client conversion behavior at runtime by mutating `client->midi_version` or filter.
- Study notes: duplex mode creates paired A/B ports and rewrites source port on forwarded events.
