# Research: sources/bpf-next/io_uring/futex.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/futex.c`
- Purpose: io_uring support for futex wait, waitv, and wake, plus cancellation and a small-object cache for wait state.
- Important symbols: `io_futex_prep()`, `io_futex_wait()`, `io_futexv_prep()/wait()`, `io_futex_wake()`, cancellation helpers, `struct io_futex_data`, `struct io_futexv_data`, and completion callbacks that turn futex wakeups into task_work completions.
- Dependencies/integration: calls into futex2/futex wait helpers from `../kernel/futex/futex.h`, uses ring submit lock, cancel hash list `ctx->futex_list`, and `alloc_cache`.
- Risks/study notes: wait requests are marked inflight early so task exit cancellation can find them; waitv ownership arbitration via `owned` bit prevents double completion/unqueue races.
