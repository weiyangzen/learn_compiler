# Research: sources/bpf-next/net/sctp/stream_sched_prio.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/sctp/stream_sched_prio.c`
Purpose: priority-based outbound stream scheduler with round-robin among streams sharing the same priority.

Important symbols/configuration: `sctp_sched_prio_get_head()`, `sctp_sched_prio_set()`, `sctp_sched_prio_sched()`, `sctp_sched_prio_unsched()`, `sctp_sched_prio_dequeue()`, `sctp_sched_prio_dequeue_done()`. `struct sctp_stream_priorities` is the shared per-priority head with `prio`, `users`, `active`, `next`.

Dependencies: per-stream `ext->prio_head` and `ext->prio_list`, stream-global `stream->prio_list`, plus common scheduler framework registration via `sctp_sched_ops_prio_init()`.

Integration role: maintains a sorted list of active priority buckets and a cyclic next-stream pointer within each bucket. It lets the stack schedule higher-priority streams first while still rotating among equals.

Risks: shared `prio_head` objects are reference-counted and discovered by scanning both active priorities and initialized streams; misuse can leak or double-free. Scheduling/unscheduling logic mutates both stream-local and priority-head lists, so list integrity is critical. Priority comparison is ascending numeric order; callers need to know whether smaller means higher priority.

Study notes: read the `prio_head` lifecycle first. The design is effectively two-level scheduling: priority bucket selection, then per-bucket RR via `prio_head->next`.
