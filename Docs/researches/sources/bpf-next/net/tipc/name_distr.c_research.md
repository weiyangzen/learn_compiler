# Research: sources/bpf-next/net/tipc/name_distr.c

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/name_distr.c`
- Purpose: distribute local service publications/withdrawals to peers and apply incoming name-distributor updates.
- Important symbols/config: `sysctl_tipc_named_timeout`; `publ_to_item()` marshals a `publication` into wire `distr_item`; `named_prepare_buf()` creates `NAME_DISTRIBUTOR` messages; bulk replay uses `msg_set_bulk()`, `msg_set_last_bulk()`, and `msg_set_named_seqno()`.
- Dependencies/integration: depends on `name_table.h`, `link.h`, and node transmit APIs. It bridges `name_table` state to network messages on publish/withdraw and replays full cluster-scope state on `tipc_named_node_up()`.
- Receive side: `tipc_named_dequeue()` enforces sequence/open-window handling for legacy vs bulk messages; `tipc_named_rcv()` updates the name table under `tn->nametbl_lock`; `tipc_publ_notify()` purges remote publications on node failure.
- Risks/study notes: sequencing is easy to misread because bulk packets can open the stream and legacy packets bypass newer sequencing; locking mixes `cluster_scope_lock` and global name-table locking; allocation failure only logs and drops distribution state, so follow how higher layers recover via bulk replay.
