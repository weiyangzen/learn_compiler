# Research: sources/bpf-next/net/sctp/stream_sched.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/sctp/stream_sched.c`
Purpose: scheduler framework glue for SCTP outbound stream scheduling. It registers scheduler implementations, switches association scheduler policy, and exposes common helpers.

Important symbols/configuration: `sctp_sched_ops_register()`, `sctp_sched_ops_init()`, `sctp_sched_set_sched()`, `sctp_sched_get_sched()`, `sctp_sched_set_value()`, `sctp_sched_get_value()`, `sctp_sched_dequeue_done()`, `sctp_sched_dequeue_common()`, `sctp_sched_init_sid()`, `sctp_sched_ops_from_stream()`.

Dependencies: per-policy ops from `stream_sched_prio.c`, `stream_sched_rr.c`, `stream_sched_fc.c`, plus an in-file FCFS baseline. Uses `sctp_stream_init_ext()` for lazy per-stream scheduler-extension allocation.

Integration role: central indirection layer between `stream.c`/outqueue code and concrete scheduling policies. Scheduler changes reinitialize per-stream extensions and reschedule already-queued chunks.

Risks: changing scheduler mid-flight is subtle; `sctp_sched_set_sched()` must rebuild scheduling metadata without losing queued message grouping. The fallback to FCFS on initialization failure avoids a dead scheduler but may leave partial state if policy init code is buggy. Several FCFS `set/get/init/enqueue` functions are intentionally trivial/no-op, so behavior depends mainly on common lists.

Study notes: understand `out_curr`: it preserves the current fragmented message across scheduler switches or preemption when interleaving is unavailable. `sctp_sched_dequeue_common()` only unlinks queues and decrements `out_qlen`; all policy-specific fairness state is handled in `dequeue_done()`.
