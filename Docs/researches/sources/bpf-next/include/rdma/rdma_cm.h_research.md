# Research: sources/bpf-next/include/rdma/rdma_cm.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/rdma_cm.h`
- Purpose: generic kernel RDMA connection manager API shared by IB, RoCE, and iWARP users.
- Important symbols: `struct rdma_cm_id`, `struct rdma_cm_event`, `struct rdma_route`, `struct rdma_addr`, `struct rdma_conn_param`, `struct rdma_ud_param`, event enum `RDMA_CM_EVENT_*`, and core APIs like `rdma_create_id`, `rdma_bind_addr`, `rdma_resolve_addr`, `rdma_resolve_route`, `rdma_create_qp`, `rdma_connect`, `rdma_listen`, `rdma_accept`, `rdma_reject`, `rdma_disconnect`, multicast helpers, and attribute setters.
- Dependencies: socket/in6 address types, `rdma/ib_addr.h`, `rdma/ib_sa.h`, and `uapi/rdma/rdma_user_cm.h`.
- Integration role: this is the transport-neutral CM surface exposed to kernel consumers. It owns route/path state, drives QP state transitions for associated QPs, and reports async events through `rdma_cm_event_handler`.
- Risks: the event model is asynchronous and stateful; destroying IDs cancels in-flight work, and some callbacks can cause object destruction on non-zero return. Mixing CM-managed QP transitions with manual verbs changes requires care.
- Study notes: understand the lifecycle in phases: create ID, bind/resolve, optionally create QP, connect/listen/accept, then disconnect/destroy. `route.path_rec` is the key IB-specific data carried through the generic layer.
