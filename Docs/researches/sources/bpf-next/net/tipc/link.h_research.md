# Research: sources/bpf-next/net/tipc/link.h

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/link.h`
- Purpose: exported link-layer API and constants.
- Important symbols/config: FSM event constants, return event bits (`TIPC_LINK_UP_EVT`, `TIPC_LINK_DOWN_EVT`, `TIPC_LINK_SND_STATE`), `MAX_PKT_DEFAULT`, and the public entry points for creation, transmit/receive, timeout, broadcast sync, tunneling, and parameter updates.
- Dependencies/integration: included by node/bearer/netlink code that drives link lifecycle and needs access to stats and tuning hooks.
- Risks: many helpers assume caller-side locking/serialization not described in this header; API breadth reflects the link layer’s centrality and makes misuse easier.
- Study notes: crypto is only indirectly exposed here via `tipc_link_mss()` and receive-path behavior in the `.c` file.
