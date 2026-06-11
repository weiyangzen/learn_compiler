# Research: sources/bpf-next/include/net/sctp/ulpqueue.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/ulpqueue.h`
- Purpose: upper-layer protocol queue interface for SCTP reassembly, ordering, partial delivery, and event propagation.
- Important symbols: `struct sctp_ulpq` with `reasm`, `reasm_uo`, and `lobby` queues; APIs like `sctp_ulpq_tail_data()`, `tail_event()`, `renege()`, `partial_delivery()`, `abort_pd()`, `skip()`, `reasm_flushtsn()`.
- Dependencies/integration: hangs off `struct sctp_association`; consumes chunks/events and bridges SCTP core to socket receive semantics.
- Risks: ordered vs unordered queues and partial-delivery state (`pd_mode`) are easy places for edge-condition bugs, especially under memory pressure or reneging.
- Study notes: this is the receive-side counterpart to `sctp_outq`; combine with `ulpevent.h` and `stream_interleave.h` when tracing inbound data delivery.
