# Research: sources/bpf-next/net/sctp/stream_sched_rr.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/sctp/stream_sched_rr.c`
Purpose: simple round-robin outbound stream scheduler.

Important symbols/configuration: `sctp_sched_rr_sched()`, `sctp_sched_rr_unsched()`, `sctp_sched_rr_next_stream()`, `sctp_sched_rr_dequeue()`, `sctp_sched_rr_dequeue_done()`. Stream-global state is `stream->rr_list` plus `stream->rr_next`.

Dependencies: per-stream scheduler extension `ext->rr_list`, common scheduler callbacks and `out_curr` behavior from `stream_sched.c`.

Integration role: activates a stream when it has queued data and cycles among active streams after each completed message.

Risks: `set/get` are no-op, so there is no per-stream tuning. Correctness relies on only moving to the next stream when a whole message is done; that behavior is enforced upstream by `sctp_sched_dequeue_done()`. Unscheduling adjusts `rr_next`, so list edge cases matter when the active set shrinks to zero or one.

Study notes: this is the clearest scheduler to study first because it exposes the framework’s expectations with minimal extra policy state.
