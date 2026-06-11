# Research: sources/bpf-next/net/tipc/node.c

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/node.c`
- Purpose: central peer-node manager for TIPC: node lifecycle, link attachment, failover/synchronization FSM, routing transmit/receive, broadcast receive state, connection tracking, and node/link/monitor/crypto netlink handlers.
- Important symbols/data structures: `struct tipc_node`, `struct tipc_link_entry`, `struct tipc_bclink_entry`, `struct tipc_sock_conn`; node FSM states/events (`SELF_UP_PEER_UP`, `NODE_FAILINGOVER`, `NODE_SYNCHING`, etc.); action flags that defer side effects until `tipc_node_write_unlock()`.
- Core flows: discovery-driven `tipc_node_create()/check_dest()`, link transitions `__tipc_node_link_up()/down()`, timer-driven keepalive/cleanup, fast-path `tipc_node_xmit()` and `tipc_rcv()`, broadcast handling (`tipc_node_bc_rcv()`), and userspace management (`tipc_nl_node_*`, optional crypto key handlers).
- Dependencies/integration: touches nearly every other TIPC subsystem: bearer/link/socket/bcast/monitor/discover/name_distr/netlink/trace/crypto. It is the runtime coordinator between message transport, node reachability, name replay, and cross-netns local fast-path delivery via `peer_net`.
- Risks/study notes: highest-complexity file in this set. Locking layers are dense (`node_list_lock`, RCU, per-node rwlock, per-link spinlocks); many functions manipulate skb ownership and deferred queues; FSM correctness gates failover/sync safety; `tipc_node_write_unlock()` performs side effects after dropping the lock, so state changes and notifications are intentionally decoupled. Start study with `tipc_rcv()`, `tipc_node_check_state()`, and link up/down paths.
