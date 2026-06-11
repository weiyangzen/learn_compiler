# Research: sources/bpf-next/io_uring/timeout.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/timeout.c`
- Purpose: timeout, linked-timeout, timeout update/remove, and timeout cancellation logic.
- Important symbols: `struct io_timeout`, `struct io_timeout_rem`, timer callbacks `io_timeout_fn()` / `io_link_timeout_fn()`, prep paths `io_timeout_prep()` / `io_link_timeout_prep()` / `io_timeout_remove_prep()`, issue paths `io_timeout()`, `io_timeout_remove()`, flush/cancel helpers, and link-disarm helpers.
- Dependencies/integration: uses `refs.h` for linked-timeout request lifetime, task_work completions from `tw.c`, cancel matching from `cancel.h`, and per-ring timeout lists/locks.
- Risks/study notes: there are three distinct modes to separate: pure timeouts, CQ-sequence-counted timeouts (`off`/`target_seq`), and linked timeouts attached to another request; multishot timeouts rearm by posting `IORING_CQE_F_MORE` and requeueing the hrtimer.
