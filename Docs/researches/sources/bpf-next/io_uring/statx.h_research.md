# Research: sources/bpf-next/io_uring/statx.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/statx.h`
- Purpose: declarations for `statx` support.
- Important symbols: `io_statx_prep`, `io_statx`, `io_statx_cleanup`.
- Dependencies/integration: part of the opcode dispatch surface.
- Risks/study notes: cleanup is necessary because prep defers pathname lifetime.
