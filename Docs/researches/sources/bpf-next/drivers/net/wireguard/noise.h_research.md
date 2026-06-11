# Research: sources/bpf-next/drivers/net/wireguard/noise.h

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/noise.h`
Purpose: definitions for replay counters, symmetric keys, keypair sets, static identity, handshake state, and crypto API declarations. Important fields: `noise_keypairs`’ current/previous/next slots, `noise_handshake.state`, timestamp/chaining/hash buffers.
Dependencies/integration: shared contract between crypto core and transport/control paths. Risks/study notes: comments document which handshake fields are immutable after init; `wg_noise_reset_last_sent_handshake()` embeds retry timing policy.
