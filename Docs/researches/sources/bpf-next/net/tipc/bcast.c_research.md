# Research: sources/bpf-next/net/tipc/bcast.c

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/tipc/bcast.c`
- Purpose: implements TIPC broadcast and multicast transmission policy, broadcast link peer management, receive-side ACK/sync handling, and multicast method switching between true broadcast and “replicast”.
- Important symbols: `struct tipc_bc_base`, `tipc_bcast_xmit`, `tipc_rcast_xmit`, `tipc_mcast_xmit`, `tipc_bcast_rcv`, `tipc_bcast_ack_rcv`, `tipc_bcast_sync_rcv`, plus bearer-destination counting and broadcast mode/ratio setters.
- Configuration/tunables: default/min broadcast window constants, runtime `sysctl_tipc_bc_retruni`, and method-selection state (`force_bcast`, `force_rcast`, `rc_ratio`, `bc_threshold`). `TIPC_MCAST_RBCTL` capability changes method re-evaluation behavior.
- Dependencies: TIPC link, bearer, socket, message, name-table, and net namespace state; many operations delegate to unseen `tipc_link_*` helpers.
- Integration role: this is the multicast fanout policy layer between sockets/messages and bearer/link transmit machinery. It also maintains the global broadcast send link and synchronizes method changes with dummy SYN messages.
- Risks: method switching is stateful and order-sensitive; bearer reachability counts can transiently differ from packet ack state by design; many paths depend on `tipc_bcast_lock`; packet cloning for multi-bearer or multi-destination send can fail under memory pressure. Study `tipc_bcast_select_xmit_method` and `tipc_mcast_filter_msg` closely.
