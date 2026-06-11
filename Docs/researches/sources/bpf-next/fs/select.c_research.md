# Research: sources/bpf-next/fs/select.c

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/select.c`
- Purpose: shared implementation of `select`, `pselect`, `poll`, and `ppoll`, including compat entry points, timeout handling, waiter registration, restart semantics, and busy-poll support.
- Important symbols/configuration: `poll_wqueues` lifecycle is managed by `poll_initwait()`, `poll_get_entry()`, and `poll_freewait()`; `__pollwake()`/`poll_schedule_timeout()` form the memory-ordering pair for wakeup correctness; `do_select()` scans bitsets and calls `vfs_poll()` per fd; `do_poll()` does the same for `struct pollfd`; `poll_select_finish()` rewrites remaining timeout unless `STICKY_TIMEOUTS` is set; compat variants mirror native logic.
- Dependencies: VFS `vfs_poll`, waitqueue API, high-resolution timers, signal mask helpers, busy-poll networking hooks (`net_busy_loop_on`, `busy_loop_current_time`, `busy_loop_timeout`), and user-copy helpers.
- Integration role: central syscall-layer glue between userspace multiplexing APIs and per-file `->poll()` implementations. All fd readiness semantics ultimately come from each file’s `vfs_poll()` result.
- Risks: duplicated native/compat logic must stay aligned; bitmap sizing and stack-vs-heap allocation paths are performance-sensitive; hot paths rely on subtle barriers and RCU/open-fd validation in `max_select_fd()`; restart behavior uses `-ERESTARTNOHAND`, so callers must preserve timeout state carefully.
- Study notes: `select` uses six bitmaps for input/output/exception plus result sets; zero timeout disables waiter registration immediately; readiness counting increments once per satisfied interest bit, not once per fd.
