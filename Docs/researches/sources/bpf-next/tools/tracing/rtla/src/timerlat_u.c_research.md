# Research: sources/bpf-next/tools/tracing/rtla/src/timerlat_u.c

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_u.c`
- Purpose: launches one user-space workload process per monitored CPU for timerlat “user threads” mode, pins and prioritizes each child, then drives tracing by blocking on per-CPU `timerlat_fd`.
- Important symbols/config: `timerlat_u_main()` sets CPU affinity, scheduler (`SCHED_FIFO` priority 95 by default or `sched_attr` override), optional cgroup membership, then opens `osnoise/per_cpu/cpu%d/timerlat_fd` from tracefs and loops on `read()`; `timerlat_u_dispatcher()` forks children and supervises them until `should_run` clears or all children exit.
- Dependencies/integration: relies on globals/helpers from `common.h` and `utils` such as `nr_cpus`, `__set_sched_attr()`, `set_pid_cgroup()`, `debug_msg()`, `fatal()`; called by higher-level timerlat orchestration through the header interface.
- Risks/study notes: supervisor polling is coarse (`sleep(1)`), shutdown is hard kill via `SIGKILL`, and `waitpid(-1, ..., WNOHANG)` handling treats any nonzero return as “a child changed” without distinguishing `-1`; the cgroup error path in `timerlat_u_main()` exits the pthread/process oddly via `pthread_exit()` after fork, worth reviewing if used heavily.
