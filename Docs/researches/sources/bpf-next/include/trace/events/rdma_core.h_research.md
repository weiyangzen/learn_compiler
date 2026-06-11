# Research: sources/bpf-next/include/trace/events/rdma_core.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/rdma_core.h`
Purpose: traces core RDMA completion-queue and memory-region operations. Important symbols/configuration: `IB_POLL_CTX_LIST` and `IB_MR_TYPE_LIST` are exported via `TRACE_DEFINE_ENUM` for user parsers; CQ events cover scheduling/rescheduling, processing latency, polling, drain completion, moderation changes, alloc/free; MR events cover alloc/integrity alloc/dereg with `IS_ERR(mr)` handling encoded in the event. Dependencies: `linux/tracepoint.h`, `rdma/ib_verbs.h`, and ktime helpers. Integration role: shared core RDMA instrumentation beneath higher-level subsystems. Risks/study notes: `cq_schedule`/`cq_reschedule` mutate `cq->timestamp` and `cq->interrupt` inside `TP_fast_assign`, so these tracepoints are not purely observational.
