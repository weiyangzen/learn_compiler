# Research: sources/bpf-next/net/tipc/monitor.c

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/monitor.c`
- Purpose: distributed peer-monitoring subsystem that maintains per-bearer peer/domain views and feeds monitoring data into link protocol messages.
- Important symbols/config: `struct tipc_mon_domain`, `struct tipc_peer`, `struct tipc_monitor`; sizing rules `MAX_MON_DOMAIN`, `MON_TIMEOUT`, `dom_size()`; state APIs `tipc_mon_peer_up/down()`, `tipc_mon_prep()`, `tipc_mon_rcv()`, `tipc_mon_get_state()`.
- Dependencies/integration: bound to `tipc_net()->monitors[bearer_id]`; link state messages carry serialized monitor domain records; netlink export functions expose monitor and peer state.
- Risks: correctness depends on circular ordered peer list maintenance, endian conversions of packed domain records, and subtle “head/local/probing” role assignment; monitoring can downgrade to inactive/full-mesh behavior based on threshold, which changes semantics.
- Study notes: local domain size is roughly square-root of cluster size; `tipc_mon_prep()` sends either a full cached domain or a short ack-only record; repeated peer-down reports (`down_cnt`) are used to decide when a peer should force link reset.
