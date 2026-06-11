# Research: sources/bpf-next/io_uring/sync.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/sync.h`
- Purpose: declarations for sync-style opcode handlers.
- Important symbols: prep/issue pairs for sync-file-range, fsync, and fallocate.
- Dependencies/integration: included by central opcode dispatch.
- Risks/study notes: no extra state is exposed; semantics live entirely in `sync.c`.
