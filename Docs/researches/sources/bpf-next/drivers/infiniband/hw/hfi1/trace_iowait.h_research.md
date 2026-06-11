# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/trace_iowait.h

Source group: `group-001985-6da968b645f0`
Grouped report: `Docs/researches/groups/group-001985-6da968b645f0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_iowait.h`
- Purpose: tracepoint definitions for iowait flag transitions.
- Important events: `hfi1_iowait_set` and `hfi1_iowait_clear`, both instantiated from `hfi1_iowait_template`.
- Dependencies/integration: includes `iowait.h` and `verbs.h`; logs wait object address, current flags, changed flag bit, and owning QP number via `iowait_to_qp()`. Relevant to `hfi1_schedule_tid_send()` and mixed IB/TID scheduling.
- Risks/study notes: small but useful when debugging stalled send progress or pending-flag churn between normal RC and TID RDMA send engines.
