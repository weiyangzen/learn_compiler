# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv-trace.h

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv-trace.h`
- Purpose: server tracepoint definitions, currently focused on IO response IMM sending.
- Important symbols:
  `TRACE_DEFINE_ENUM` for server states, `show_rtrs_srv_state()`, and `TRACE_EVENT(send_io_resp_imm, ...)`.
- Captured fields:
  request direction, invalidate flags, `msg_id`, `wr_cnt`, `signal_interval`, server path state, errno, and session name.
- Dependencies:
  Linux tracepoint API and forward declarations for server types.
- Integration role:
  instrumentation hook used in `rtrs-srv.c` before composing RDMA/IMM responses.
- Risks:
  trace payload copies `kobject_name(&srv_path->kobj)` into a fixed `NAME_MAX` array; safe here but worth noting as it assumes the kobject name is already established.
- Study notes:
  the tracepoint is good for reconstructing response behavior under `always_invalidate` vs per-request invalidation.
