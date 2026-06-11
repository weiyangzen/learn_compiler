# Research: sources/bpf-next/include/net/sctp/stream_sched.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/stream_sched.h`
- Purpose: interface for SCTP outbound stream schedulers.
- Important symbols: `struct sctp_sched_ops` with per-stream property ops, init/free hooks, enqueue/dequeue hooks, and scheduler registration APIs (`sctp_sched_ops_register`, `*_prio_init`, `*_rr_init`, `*_fc_init`, `*_wfq_init`).
- Dependencies/integration: used by `struct sctp_outq` and `struct sctp_stream`; supports selecting scheduler type and per-stream scheduler values on associations.
- Risks: scheduler hooks affect fairness, ordering, and backlog semantics. API mixes stream lifecycle with runtime dequeue behavior, so implementations must honor both.
- Study notes: the header exposes a pluggable scheduling framework rather than one algorithm. Compare with stream extension fields in `structs.h` to see scheduler-specific storage.
