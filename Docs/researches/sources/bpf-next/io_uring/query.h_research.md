# Research: sources/bpf-next/io_uring/query.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/query.h`
- Purpose: minimal declaration for the query registration handler.
- Important symbols: `io_query(void __user *arg, unsigned nr_args)`.
- Dependencies/integration: consumed by `register.c` for `IORING_REGISTER_QUERY`, including blind registration mode.
- Risks/study notes: small header, but it marks query as a registration-side feature rather than a normal SQE opcode.
