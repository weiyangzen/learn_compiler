# Research: sources/bpf-next/io_uring/uring_cmd.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/uring_cmd.h`
- Purpose: declarations and async-state struct for `uring_cmd`.
- Important symbols: `struct io_async_cmd`, prep/issue/cleanup declarations, cancellation helper, multishot CQE32 helper, command-cache free helper.
- Dependencies/integration: shared by generic core and individual drivers using `io_uring/cmd.h`.
- Risks/study notes: `struct io_async_cmd` stores two SQEs, reflecting SQE128 support and deferred SQE copy requirements.
