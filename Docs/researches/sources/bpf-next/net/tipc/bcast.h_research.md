# Research: sources/bpf-next/net/tipc/bcast.h

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/tipc/bcast.h`
- Purpose: public internal header for TIPC broadcast/multicast support.
- Important symbols: `struct tipc_nlist` (local/remote destination set), `struct tipc_mc_method` (sticky broadcast-vs-replicast decision plus deferred queue), broadcast mode constants, and exported broadcast/multicast APIs.
- Dependencies: `core.h`, `struct tipc_link`, `struct tipc_msg`, SKB queues, and `tipc_net(net)->bclock`/`bcl`.
- Integration role: exposes the lock helpers, sender-link accessor, node-list API, and broadcast control hooks used by other TIPC compilation units.
- Risks/study notes: `tipc_mc_method` caches prior method selection with expiry, so callers must preserve it across sends if they want ordering-friendly behavior.
