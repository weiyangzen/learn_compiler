# Research: sources/bpf-next/net/tipc/group.c

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/group.c`
- Purpose: implements TIPC group messaging membership, per-member flow control, broadcast ordering, and group protocol control messages.
- Important symbols/config: member FSM `enum mbr_state`; `struct tipc_member` and `struct tipc_group`; flow-control constants `ADV_UNIT/ADV_IDLE/ADV_ACTIVE`; protocol helpers `tipc_group_proto_xmit()/tipc_group_proto_rcv()`; receive filtering in `tipc_group_filter_msg()`.
- Dependencies/integration: ties together name subscriptions (`tipc_topsrv_kern_subscr`), node distribution transmit, socket wakeups via `open`, multicast/broadcast sequencing, and diag export via `tipc_group_fill_sock_diag()`.
- Risks: member state transitions are subtle, especially reclaim/remit paths and broadcast ack tracking; ordering uses deferred queues keyed by group broadcast sequence, so off-by-one errors would misdeliver or stall messages; receive window accounting is in blocks, not bytes.
- Study notes: members live in an RB-tree keyed by `(node,port)` plus auxiliary lists for `active`, `pending`, and `small_win`; the code distinguishes “receiver” vs “sender” eligibility by member state, not by separate role objects.
