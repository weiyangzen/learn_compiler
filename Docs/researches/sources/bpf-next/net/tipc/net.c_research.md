# Research: sources/bpf-next/net/tipc/net.c

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/net.c`
- Purpose: network-mode initialization/finalization and generic-netlink handlers for node identity/network ID/legacy address configuration.
- Important symbols/flows: `tipc_net_init()`, private `tipc_net_finalize()`, `tipc_net_finalize_work()`, `tipc_net_stop()`, `tipc_nl_net_dump()`, `__tipc_nl_net_set()/tipc_nl_net_set()`, and `tipc_nl_net_addr_legacy_get()`.
- Dependencies/integration: ties together `name_distr`, sockets, monitor, node, broadcast, link, and netlink. `tipc_net_finalize()` sets the node address, reinitializes local subsystems, and publishes a `TIPC_NODE_STATE` name.
- Risks: one-time identity/address semantics are enforced (`tipc_own_id()`, `cmpxchg(&tn->node_addr, 0, addr)`); netlink set paths must run under RTNL; legacy address mode and 128-bit node-id mode are handled as separate cases and should not be conflated.
- Study notes: this file is mostly orchestration, not routing logic; the notable side effect is the local name-table publication triggered when finalizing network mode.
