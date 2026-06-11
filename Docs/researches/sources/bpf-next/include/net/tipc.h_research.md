# Research: sources/bpf-next/include/net/tipc.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/tipc.h`

- Purpose: small TIPC header utility for receive-packet steering key selection.
- Important symbols/configuration: `KEEPALIVE_MSG_MASK`; `tipc_hdr_rps_key()` returns source-node identity for normal messages and randomizes keepalive probe keys.
- Dependencies: `tipc_basic_hdr` wire layout, host-endian conversion via `ntohl`, entropy from `get_random_bytes()`.
- Integration role: supports RPS/load distribution without pinning keepalive traffic to a single core.
- Risks/study notes: relies on exact header bit mask interpretation; keepalive detection is heuristic by masked `w[0]`, so format changes would alter steering behavior.
