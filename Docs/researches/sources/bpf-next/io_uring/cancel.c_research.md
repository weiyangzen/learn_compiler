# Research: sources/bpf-next/io_uring/cancel.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/cancel.c`
- Purpose: async/sync cancellation engine for io_uring requests across io-wq, poll, timeouts, waitid, futex, deferred work, and ring teardown.
- Important symbols: `io_cancel_req_match()`, `io_async_cancel_prep()/io_async_cancel()`, `io_sync_cancel()`, `io_try_cancel()`, `io_cancel_remove[_all]()`, `io_uring_cancel_generic()`, and helpers for linked-request safety.
- Dependencies/integration: touches many subsystems (`io_wq`, poll, timeout, waitid, futex, SQPOLL, per-task tctx tracking, linked requests, task work).
- Risks/study notes: matching semantics depend on flag combinations (`FD`, `ANY`, `USERDATA`, `OP`, `ALL`) and per-cancel sequence numbers to avoid double-matching; cancellation paths intentionally distinguish pending vs running work.
