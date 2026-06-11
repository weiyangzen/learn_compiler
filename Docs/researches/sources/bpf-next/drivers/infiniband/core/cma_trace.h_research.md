# Research: sources/bpf-next/drivers/infiniband/core/cma_trace.h

Source group: `group-001965-75400ad5fcf5`
Grouped report: `Docs/researches/groups/group-001965-75400ad5fcf5_research.md`

## `sources/bpf-next/drivers/infiniband/core/cma_trace.h`
Tracepoint definitions for the RDMA CMA. It provides stable instrumentation around the CMA FSM, QP lifecycle, request handling, event callbacks, and device add/remove.

Important symbols and configuration:
- Event classes: `cma_fsm_class`, `cma_qp_class`, `cma_client_class`.
- Concrete events include `cm_send_req`, `cm_send_rep`, `cm_send_rtu`, `cm_send_rej`, `cm_disconnect`, `cm_id_attach`, `cm_qp_create`, `cm_req_handler`, `cm_event_handler`, `cm_event_done`, `cm_add_one`, `cm_remove_one`.
- Uses `TRACE_DEFINE_ENUM` plus `rdma_show_qp_type()` to print QP types symbolically.
- Stores `cm_id` from `id_priv->res.id`, `tos`, QP number, and raw source/destination socket addresses.

Dependencies and integration role:
- Depends on `trace/misc/rdma.h` for symbolic printers such as `rdma_show_cm_event()` and `rdma_show_ib_cm_event()`.
- Included by CMA core for observability without affecting control flow.

Risks and study notes:
- Trace schemas assume `sockaddr_in6`-sized buffers for all addresses; printing relies on kernel `%pISpc` formatting.
- Good entry point for operational understanding: the event names mirror CMA state transitions and packet sends closely.
