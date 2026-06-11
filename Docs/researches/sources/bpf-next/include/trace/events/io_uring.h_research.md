# Research: sources/bpf-next/include/trace/events/io_uring.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/io_uring.h`
- Purpose: broad observability for io_uring lifecycle, request submission/defer/link/failure, async work, completions, CQ overflow, task work, and polling.
- Important symbols: creation/registration events, many per-request events keyed by `req`, `ctx`, and `user_data`, plus dynamic opcode strings via `io_uring_get_opcode(req->opcode)`. `io_uring_complete` handles 32-byte CQEs by conditionally exposing `big_cqe[0..1]`.
- Dependencies/integration: depends on internal io_uring structs (`io_kiocb`, `io_ring_ctx`, `io_uring_cqe`, `io_wq_work`) and uapi flags/opcodes. Risk/study note: this header is tightly coupled to internal struct layouts and flag meanings; excellent for flow study, but consumers must version-match the kernel.
