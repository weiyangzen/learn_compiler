# Research: sources/bpf-next/net/tipc/link.c

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/link.c`
- Purpose: central TIPC link-layer implementation: FSM, sequencing, retransmission, congestion windowing, fragmentation/bundling, broadcast support, failover/synchronization tunneling, protocol messaging, and netlink stats export.
- Important symbols/config: `struct tipc_link`, `struct tipc_stats`, FSM state constants (`LINK_*`), `tipc_link_xmit()/tipc_link_rcv()/tipc_link_timeout()`, `tipc_link_fsm_evt()`, gap-ack support, backlog/window control, broadcast init/ack/nack handlers, and crypto-aware `tipc_link_mss()`.
- Dependencies/integration: heavily coupled to broadcast code, bearer MTU, monitor subsystem, discovery, socket wakeups, name distribution, tracepoints, and optional crypto (`MSG_CRYPTO` handling plus `EMSG_OVERHEAD` sizing).
- Risks: this is high-complexity transport logic with many interacting queues (`transmq`, `backlogq`, `deferdq`, `wakeupq`, failover queues); backward-compatibility branches for peers lacking newer capabilities widen the state space; retransmission failure detection and gap-ack handling are especially error-prone.
- Study notes: unicast and broadcast links share machinery but keep distinct roles (`bc_sndlink` vs `bc_rcvlink`); protocol `STATE_MSG` piggybacks monitor data and gap-ack blocks; `tipc_link_reset()` is a full transport-state scrub, not just an FSM change.
