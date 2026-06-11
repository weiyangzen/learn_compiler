# Research: sources/bpf-next/drivers/net/wireguard/peer.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/peer.c`
Purpose: peer object lifecycle: creation, reference management, teardown, cache init/uninit. Important symbols: `wg_peer_create`, `wg_peer_remove`, `wg_peer_remove_all`, `wg_peer_get_maybe_zero`, `wg_peer_put`.
Dependencies/integration: wires a new peer into handshakes, timers, endpoint cache, NAPI, allowed IPs, pubkey hash table, work items, and staged queues. Risks/study notes: removal is deliberately split into “make dead” then post-`synchronize_net()` cleanup to stop cross-context reference handoff; teardown sequencing around workqueues/NAPI is subtle.
