# Research: sources/bpf-next/io_uring/poll.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/poll.h`
- Purpose: poll data structures and public poll helper declarations.
- Important symbols: `struct io_poll`, `struct async_poll`, `IO_APOLL_*` return codes, `io_poll_multishot_retry()`.
- Dependencies/integration: shared by pure poll ops and by other ops that arm async poll (`io_arm_apoll`, `io_arm_poll_handler`).
- Risks/study notes: the inline retry helper assumes the caller already owns the poll request; misuse would corrupt the `poll_refs` state machine.
