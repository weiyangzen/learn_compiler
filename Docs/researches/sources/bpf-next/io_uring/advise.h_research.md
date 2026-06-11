# Research: sources/bpf-next/io_uring/advise.h

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/advise.h`
- Purpose: declarations for the advise opcode handlers.
- Integration: consumed by core opcode definition/dispatch code; no feature guards here, so callers rely on `.c` runtime `#if` behavior.
