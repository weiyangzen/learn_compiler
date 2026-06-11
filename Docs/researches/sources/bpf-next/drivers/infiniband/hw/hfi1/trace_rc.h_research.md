# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/trace_rc.h

Source group: `group-001985-6da968b645f0`
Grouped report: `Docs/researches/groups/group-001985-6da968b645f0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_rc.h`
- Purpose: RC transport tracepoints for send/ack/error/completion paths.
- Important events: `hfi1_sendcomplete`, `hfi1_ack`, `hfi1_rcv_error`, `hfi1_rc_completion`, and `hfi1_rc_ack_do`. Payload includes QP number plus PSN and several sender/receiver PSN fields.
- Dependencies/integration: heavily aligned with `rvt_qp` RC state machine. `tid_rdma.c` uses many of the same QP fields, so these events help correlate TID-specific behavior with the base RC transport.
- Risks/study notes: this is the generic RC lens; use it together with TID tracepoints to distinguish transport-level retries/errors from TID flow/resource issues.
