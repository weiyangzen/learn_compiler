# Research: sources/bpf-next/io_uring/splice.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/splice.h`
- Purpose: declarations for splice/tee prep, issue, and cleanup.
- Important symbols: `io_tee_*`, `io_splice_*`.
- Dependencies/integration: consumed by opcode dispatch code elsewhere.
- Risks/study notes: cleanup function is part of the contract because fixed-file input may hold a resource-node reference.
