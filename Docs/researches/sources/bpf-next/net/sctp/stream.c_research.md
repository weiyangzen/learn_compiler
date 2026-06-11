# Research: sources/bpf-next/net/sctp/stream.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/sctp/stream.c`
Purpose: core SCTP stream lifecycle and stream-reconfiguration logic. It allocates input/output stream state, migrates queued data when stream counts change, and implements RFC-style stream reset/add-stream request/response handling.

Important symbols/configuration: `sctp_stream_init()`, `sctp_stream_update()`, `sctp_stream_free()`, `sctp_stream_clear()`, `sctp_send_reset_streams()`, `sctp_send_reset_assoc()`, `sctp_send_add_streams()`, and the `sctp_process_strreset_*()` handlers. `asoc->strreset_chunk`, `strreset_outstanding`, `strreset_inseq/outseq`, and `strreset_result[]` are the key reconf state machine fields.

Dependencies: scheduler callbacks from `stream_sched*` via `sctp_sched_ops_from_stream()`, chunk builders/senders like `sctp_make_strreset_*()` and `sctp_primitive_RECONF()`, TSN helpers from `tsnmap`, timer ownership on `transport->reconf_timer`, and ULP notifications via `sctp_ulpevent_make_*reset/change_event()`.

Integration role: sits between user-visible SCTP socket operations and transport/outqueue state. It coordinates stream topology changes with scheduler queues, on-wire RE-CONFIG chunks, and notification delivery.

Risks: many paths mutate association state before transmission succeeds, then roll back conditionally; correctness depends on `strreset_outstanding` and timer/chunk refcount symmetry. Queue-emptiness checks gate resets and association TSN reset; races or missed unscheduling could corrupt stream state. `sctp_stream_outq_migrate()` explicitly moves per-stream `ext` scheduler storage, so scheduler implementations must tolerate ownership transfer.

Study notes: follow the two-phase pattern: validate peer capability and local policy, build/send reconf chunk, then later reconcile state in `sctp_process_strreset_resp()`. The duplicate/old-request handling is sequence-based and caches the previous two results, which matters for retransmitted peer requests.
