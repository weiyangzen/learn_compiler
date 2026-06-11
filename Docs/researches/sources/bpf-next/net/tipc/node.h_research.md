# Research: sources/bpf-next/net/tipc/node.h

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/node.h`
- Purpose: exported node-management interface plus peer capability bitmap definitions.
- Important symbols/config: capability bits like `TIPC_TUNNEL_ENHANCED`, `TIPC_NAGLE`, `TIPC_NAMED_BCAST`; aggregate `TIPC_NODE_CAPABILITIES`; `INVALID_BEARER_ID`.
- Dependencies/integration: includes `addr.h`, `net.h`, `bearer.h`, `msg.h`; exposes APIs for node creation, lookup helpers, routing transmit, subscriptions, monitor/netlink, and optional crypto key management.
- Risks: the capability mask is protocol-significant and directly influences behavior in `node.c` and name distribution; callers must handle optional `CONFIG_TIPC_CRYPTO` exports and `INVALID_BEARER_ID` correctly.
- Study notes: read alongside `node.c` to map each exported function to either routing, discovery, or management responsibilities.
