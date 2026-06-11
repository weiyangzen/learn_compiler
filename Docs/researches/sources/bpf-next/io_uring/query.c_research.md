# Research: sources/bpf-next/io_uring/query.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/query.c`
- Purpose: handles `IORING_REGISTER_QUERY` by filling user-provided query headers and payloads.
- Important symbols: `union io_query_data`, `io_query_ops()`, `io_query_zcrx()`, `io_query_scq()`, `io_handle_query_entry()`, `io_query()`.
- Dependencies/integration: depends on UAPI query structs/constants from `linux/io_uring/query.h` and feature constants from core io_uring and `zcrx.h`.
- Risks/study notes: bounded by `IO_MAX_QUERY_SIZE` and `IO_MAX_QUERY_ENTRIES` to limit malformed chains; query walking follows `hdr.next_entry`, so cycles are explicitly capped with `-ERANGE`.
