# Research: sources/bpf-next/drivers/infiniband/core/cm_trace.h

Source group: `group-001964-de7cd614207c`
Grouped report: `Docs/researches/groups/group-001964-de7cd614207c_research.md`

## `sources/bpf-next/drivers/infiniband/core/cm_trace.h`
- `Purpose:` Declares the CM tracepoint schema used by `cm.c` for protocol-state debugging and observability.
- `Important symbols/configuration:` Defines trace enums and string renderers for `ib_cm_state`, `ib_cm_lap_state`, and `ib_cm_rej_reason`. Event classes `icm_id_class`, `icm_local_class`, and `icm_remote_class` reduce boilerplate. Concrete events cover sends (`icm_send_req/rep/...`), rejects, state-machine errors, handler errors, and MAD send failures. `TRACE_INCLUDE_PATH` points at `../../drivers/infiniband/core`, and `TRACE_SYSTEM` is `ib_cma`.
- `Dependencies:` Linux tracepoint infrastructure, `rdma/ib_cm.h`, and `trace/misc/rdma.h` helpers like `rdma_show_ib_cm_event()` and `rdma_show_wc_status()`.
- `Integration role:` Supplies the trace hooks invoked throughout `cm.c`, especially on state transitions, duplicate/stale handling, and error branches.
- `Risks and study notes:` Trace ABI stability matters for tooling consumers. `TRACE_SYSTEM ib_cma` names the subsystem differently from the file/module naming, so trace users need to look for `ib_cma` events rather than `ib_cm`.
