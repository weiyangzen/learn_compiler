# Research: sources/bpf-next/io_uring/uring_cmd.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/uring_cmd.c`
- Purpose: generic `uring_cmd` support, including prep, completion, cancelability, SQE copying, fixed-buffer import, and multishot CQE helpers.
- Important symbols: async cache cleanup (`io_cmd_cache_free`, `io_req_uring_cleanup`), cancelable tracking (`io_uring_cmd_mark_cancelable`, `io_uring_try_cancel_uring_cmd`), completion helper `__io_uring_cmd_done()`, prep/issue (`io_uring_cmd_prep`, `io_uring_cmd`), fixed import helpers, multishot helpers (`io_cmd_poll_multishot`, `io_uring_cmd_buffer_select`, `io_uring_mshot_cmd_post_cqe`).
- Dependencies/integration: bridges file `f_op->uring_cmd*` methods with io_uring request lifecycle, uses `rsrc.c` fixed-buffer import, `kbuf` provided-buffer machinery, and poll arming for multishot notification.
- Risks/study notes: completion path must remove cancelable registration before posting CQEs; `IORING_SETUP_SQE128`/`CQE32` materially change copied SQE size and completion layout; multishot support is tightly coupled to provided-buffer selection semantics.
