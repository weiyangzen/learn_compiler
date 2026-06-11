# Research: sources/bpf-next/io_uring/statx.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/statx.c`
- Purpose: async `statx` request prep/issue/cleanup.
- Important symbols: `struct io_statx`, `io_statx_prep()`, `io_statx()`, `io_statx_cleanup()`.
- Dependencies/integration: uses delayed pathname capture from `../fs/internal.h` and calls `do_statx()`.
- Risks/study notes: rejects fixed-file requests, always forces async, and stores both lookup flags and user result buffer directly from the SQE.
