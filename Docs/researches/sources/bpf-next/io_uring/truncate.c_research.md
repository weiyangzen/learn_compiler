# Research: sources/bpf-next/io_uring/truncate.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/truncate.c`
- Purpose: implements async `ftruncate`.
- Important symbols: `struct io_ftrunc`, `io_ftruncate_prep()`, `io_ftruncate()`.
- Dependencies/integration: calls `do_ftruncate()` and forces async execution.
- Risks/study notes: prep rejects most SQE side fields; issue path treats all nonblocking submission as unexpected via `WARN_ON_ONCE`.
