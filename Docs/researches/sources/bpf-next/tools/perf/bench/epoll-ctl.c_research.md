# Research: sources/bpf-next/tools/perf/bench/epoll-ctl.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/epoll-ctl.c`
- Purpose: benchmarks concurrent `epoll_ctl()` add/mod/del workloads on a shared epoll instance, optionally with nested epoll hierarchies and randomized operations.
- Important symbols/configuration: worker synchronization via `thread_lock`/conds, `nest_epollfd()`, `do_epoll_op()`, `do_random_epoll_op()`, and stats aggregation in `all_stats[]`.
- Dependencies/integration/risks: gated by `HAVE_EVENTFD_SUPPORT`; nesting logic uses one global `epollfdp` buffer, and RLIMIT_NOFILE is raised aggressively, so failures may be environment-driven rather than algorithmic.
