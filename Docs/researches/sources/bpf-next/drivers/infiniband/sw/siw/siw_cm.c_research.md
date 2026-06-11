# Research: sources/bpf-next/drivers/infiniband/sw/siw/siw_cm.c

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_cm.c`
- Purpose: implements connection management over TCP for SoftiWARP, including active connect, passive listen/accept, MPA request/reply handshake, CEP lifecycle, socket callback swapping, and CM workqueue processing.
- Important symbols/configuration: `rtr_type` and `relaxed_ird_negotiation` shape MPAv2 peer-to-peer/RTR behavior; `siw_connect`, `siw_accept`, `siw_reject`, `siw_create_listen`, `siw_destroy_listen` are the RDMA CM entry points; `siw_cm_queue_work()` drives serialized handling via `siw_cm_wq`.
- Dependencies/integration: depends on `siw_cm.h` CEP definitions, `siw.h` QP/socket callbacks, TCP socket APIs, and RDMA IWCM events. It hands off established sockets to QP RX/TX callbacks and reports state back through `iw_cm_id->event_handler`.
- Risks: heavy state/refcount coordination around `cep->state`, `cep->listen_cep`, `cep->cm_id`, `cep->qp`, socket callback replacement, and delayed-work cancellation. Error paths are dense; double-put or stale callback/socket association bugs would be easy here.
- Study notes: trace the passive path as `LISTENING -> ACCEPT work -> AWAIT_MPAREQ -> CONNECT_REQUEST -> accept/reject`; active path as `CONNECTING -> AWAIT_MPAREP -> CONNECT_REPLY/ESTABLISHED`. The `siw_cm_work_handler()` switch is the control center.
