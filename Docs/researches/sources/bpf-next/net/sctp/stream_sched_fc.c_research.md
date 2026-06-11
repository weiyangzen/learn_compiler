# Research: sources/bpf-next/net/sctp/stream_sched_fc.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/sctp/stream_sched_fc.c`
Purpose: fair-capacity (`SCTP_SS_FC`) and weighted-fair-queueing (`SCTP_SS_WFQ`) outbound schedulers.

Important symbols/configuration: `sctp_sched_fc_sched()`, `sctp_sched_fc_enqueue()`, `sctp_sched_fc_dequeue()`, `sctp_sched_fc_dequeue_done()`, `sctp_sched_fc_sched_all()`, `sctp_sched_fc_unsched_all()`. WFQ differs mainly by `sctp_sched_wfq_set/get()` using `soute->fc_weight`; FC set/get are currently no-op.

Dependencies: uses per-stream extension fields `fc_list`, `fc_length`, `fc_weight`, and each stream’s `ext->outq`. Registered into the common scheduler table by `sctp_sched_ops_fc_init()` and `sctp_sched_ops_wfq_init()`.

Integration role: gives SCTP RFC 8260-style fair schedulers a sorted active-stream list on `stream->fc_list`, selecting streams by accumulated sent length normalized by weight.

Risks: `sctp_sched_fc_set/get()` returning no-op suggests plain FC currently ignores configurable weights entirely, while WFQ honors them. Ordering relies on list insertion with cross-multiplied comparisons; mistakes here change fairness globally. Overflow mitigation subtracts `U32_MAX >> 2` from all active lengths, which is approximate but intended to preserve relative order.

Study notes: focus on `fc_length` semantics: it is not queue depth but cumulative serviced bytes. Dequeue chooses the current stream or head of sorted active list; `dequeue_done()` updates service and repositions the stream.
