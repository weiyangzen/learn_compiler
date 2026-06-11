# Research: sources/bpf-next/tools/perf/bench/epoll-wait.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/epoll-wait.c`
- Purpose: benchmarks `epoll_wait()` throughput under single-queue or per-thread multi-queue models, with support for `EPOLLONESHOT`, edge-triggered mode, nesting, and randomized writer behavior.
- Important symbols/configuration: worker/writer thread split, `workerfn()`, `writerfn()`, `nest_epollfd()`, `multiq`, `oneshot`, `et`, `nonblocking`, and throughput stats.
- Dependencies/integration/risks: also gated by `HAVE_EVENTFD_SUPPORT`; correctness of the workload depends on writer pressure keeping fds ready, and the global `epollfdp` nesting storage is shared even in multi-queue mode.
