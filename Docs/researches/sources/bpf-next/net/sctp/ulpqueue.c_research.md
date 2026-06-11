# Research: sources/bpf-next/net/sctp/ulpqueue.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/sctp/ulpqueue.c`
Purpose: receive-side ULP queue manager for DATA chunks: reassembly, SSN-based ordered delivery, partial delivery, reneging under memory pressure, and delivery into socket queues.

Important symbols/configuration: `sctp_ulpq_init/free/flush`, `sctp_ulpq_tail_data()`, `sctp_ulpq_tail_event()`, `sctp_ulpq_partial_delivery()`, `sctp_ulpq_abort_pd()`, `sctp_ulpq_skip()`, `sctp_ulpq_renege()`, `sctp_make_reassembled_event()`, and the internal `reasm/order` helpers.

Dependencies: `ulpevent.c` for event creation/freeing, stream SSN helpers, TSN map state, socket receive queues and `sctp_sock` partial-delivery controls (`pd_mode`, `pd_lobby`, `frag_interleave`, `pd_point`).

Integration role: classic SCTP DATA receive path when interleaving is not enabled. It transforms wire-ordered fragments into application-visible messages while enforcing stream ordering and managing partial-delivery semantics across associations sharing a socket.

Risks: partial-delivery is tricky because socket-global and association-local PD state interact. Reneging frees queued events and rewinds TSN knowledge through `sctp_tsnmap_renege()`, so ordering of free vs map updates matters. `sctp_make_reassembled_event()` may copy the first fragment if the skb is cloned, which complicates ownership and fraglist handling.

Study notes: start with `sctp_ulpq_tail_data()` to see the pipeline: make event, reassemble, order, queue. Compare with `stream_interleave.c`, which replaces the ordering/reassembly logic for I-DATA associations.
