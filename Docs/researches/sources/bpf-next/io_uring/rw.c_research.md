# Research: sources/bpf-next/io_uring/rw.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/rw.c`
- Purpose: main read/write engine for scalar, vectored, fixed-buffer, multishot-read, and iopoll paths.
- Important symbols: `struct io_rw`, async import/recycle helpers, prep variants (`io_prep_read*`, `io_prep_write*`), execution paths (`io_read`, `io_write`, `io_read_fixed`, `io_write_fixed`, `io_read_mshot`), completion callbacks (`io_complete_rw*`, `io_req_rw_complete`), and iopoll loop (`io_do_iopoll`).
- Dependencies/integration: uses fixed-buffer import from `rsrc.c`, buffer selection from `kbuf.h`, poll support from `poll.c`, alloc caches, fsnotify, kiocb/file ops, and task_work completion from `tw.c`.
- Risks/study notes: behavior changes heavily with flags: NOWAIT, IOPOLL, fixed buffers, provided buffers, metadata PI, multishot, and buffered retry via page waitqueue; partial IO reissue logic restores iter/meta state explicitly, which is central to correctness.
