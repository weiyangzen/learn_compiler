# Research: sources/bpf-next/io_uring/msg_ring.h

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/msg_ring.h`
Minimal interface for message-ring support. It declares synchronous helper `io_uring_sync_msg_ring()`, async prep/issue functions, and cleanup hook `io_msg_ring_cleanup()`. Dependencies are intentionally light. Integration role is simply wiring opdef and core code to the implementation. Study notes: no policy here; semantics live in `msg_ring.c`.
