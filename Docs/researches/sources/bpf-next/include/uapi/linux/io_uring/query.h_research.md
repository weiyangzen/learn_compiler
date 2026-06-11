# Research: sources/bpf-next/include/uapi/linux/io_uring/query.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/io_uring/query.h`
- Purpose: structured query interface for introspecting io_uring capabilities.
- Important symbols: `struct io_uring_query_hdr`; query op enum `IO_URING_QUERY_*`; payload structs `io_uring_query_opcode`, `io_uring_query_zcrx`, `io_uring_query_scq`.
- Dependencies/integration: depends on `linux/types.h`; referenced by `IORING_REGISTER_QUERY` in `io_uring.h`.
- Risks: new 2026 API surface; callers must chain/size entries using `next_entry` and `size` correctly. Some queries do not require an existing ring, others likely do.
- Study notes: unlike `io_uring_probe`, this aims to describe broader capability spaces, not just SQE opcode availability.
