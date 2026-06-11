# Research: sources/bpf-next/net/tipc/topsrv.h

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tipc/topsrv.h`
Small internal header defining topology-server-facing filter bits and the minimal event/subscription API used elsewhere. `TIPC_SUB_CLUSTER_SCOPE`, `TIPC_SUB_NODE_SCOPE`, and `TIPC_SUB_NO_STATUS` are the notable flags, while `tipc_topsrv_queue_evt()` and kernel subscribe/unsubscribe helpers define the integration boundary.

Its main role is to keep topology service policy decoupled from socket and name-table code. Study note: this file matters mostly because these flag values participate in user-visible subscription semantics and event filtering.
