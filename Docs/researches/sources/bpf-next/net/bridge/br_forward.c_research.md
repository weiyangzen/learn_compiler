# Research: sources/bpf-next/net/bridge/br_forward.c

Source group: `group-004038-e537d431cf2d`
Grouped report: `Docs/researches/groups/group-004038-e537d431cf2d_research.md`

## `sources/bpf-next/net/bridge/br_forward.c`
Purpose: packet egress path for bridge forwarding, including direct forwarding, flooding, multicast replication, VLAN egress handling, and bridge netfilter hooks.

- `should_deliver` is the main egress gate: it checks hairpin allowance, STP/MST forwarding state, VLAN egress policy, switchdev egress permission, and isolation.
- `__br_forward`, `br_forward_finish`, and `br_dev_queue_push_xmit` implement the actual send path. They restore Ethernet headers, handle VLAN/network header adjustments, clear fake routing state, set switchdev offload marks, and run `NF_BR_FORWARD` or `NF_BR_LOCAL_OUT` / `NF_BR_POST_ROUTING`.
- `br_forward` handles unicast-to-one-port delivery, including backup-port redirection when `to->backup_port` exists and the main destination link is down.
- Flooding paths are `br_flood` for generic unicast/multicast/broadcast flooding and `br_multicast_flood` for MDB-driven multicast fanout. `deliver_clone` and `maybe_deliver` use clone-last semantics to minimize copying.
- Integration role: consumes FDB/MDB decisions made upstream in [br_input.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_input.c); honors multicast state from [br_mdb.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_mdb.c); depends on VLAN/switchdev helpers from `br_private.h`.
- Risks/study notes: forwarding behavior is distributed across flags (`BR_FLOOD`, `BR_MCAST_FLOOD`, `BR_BCAST_FLOOD`, `BR_PROXYARP`, isolation, backup NHID); clone/error paths affect drop accounting; local-origin and netpoll branches bypass the normal forward hook sequence.
