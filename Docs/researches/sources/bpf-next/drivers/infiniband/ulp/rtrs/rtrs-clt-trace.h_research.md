# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt-trace.h

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt-trace.h`
- Purpose: tracepoint declarations for RTRS client connection/path state transitions.
- Important symbols/configuration: `TRACE_SYSTEM rtrs_clt`; enums for client path states (`RTRS_CLT_CONNECTING` through `RTRS_CLT_DEAD`); event class `rtrs_clt_conn_class`; concrete events `rtrs_clt_reconnect_work`, `rtrs_clt_close_conns`, `rtrs_rdma_error_recovery`.
- Dependencies: Linux tracepoint framework and visible definitions of `struct rtrs_clt_path` / `struct rtrs_clt_sess`. `TP_fast_assign` reads reconnect counters and `kobject_name(&clt_path->kobj)`.
- Integration role: provides structured observability for reconnect/close/error-recovery flows, exposing state, attempt counters, and session name.
- Risks and study notes: `memcpy(__entry->sessname, kobject_name(...), NAME_MAX)` copies a fixed size without explicit terminator logic in this file; correctness depends on source naming behavior and buffer contents.
