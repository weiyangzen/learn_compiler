# Research: sources/bpf-next/io_uring/waitid.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/waitid.c`
- Purpose: async `waitid` implementation using child-exit waitqueues and task_work completion.
- Important symbols: `struct io_waitid`, `struct io_waitid_async`, `io_waitid_prep()`, `io_waitid()`, callback `io_waitid_cb()`, waitqueue wake function `io_waitid_wait()`, cancellation/removal helpers.
- Dependencies/integration: uses kernel wait helpers from `../kernel/exit.h`, cancellation infrastructure, compat siginfo copyout, and ring-side hash tracking in `ctx->waitid_list`.
- Risks/study notes: request state is protected by a custom `refs` atomic with cancel bit and ownership semantics similar to poll; the async path can rearm on `-ERESTARTSYS`, so race handling between wakeup and cancel is central.
