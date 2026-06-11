# Research: sources/bpf-next/tools/perf/bench/sched-messaging.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/bench/sched-messaging.c`
- Purpose: hackbench-style scheduler/IPC benchmark with configurable process vs thread mode and pipe vs `socketpair()` transport.
- Important symbols: global knobs `use_pipes`, `nr_loops`, `thread_mode`, `num_groups`; `sender_context` and `receiver_context`; `fdpair()` abstracts IPC primitive; `ready()` implements start barrier via one ready fd and one wake fd; `group()` creates 20 receivers plus 20 senders per group.
- Dependencies: POSIX threads, fork/wait, `poll`, `socketpair`, Linux list API, perf bench output format via `bench_format`.
- Integration role: invoked as `perf bench sched messaging`; models scheduler wakeups plus IPC throughput for many workers.
- Risks: `reap_worker()` uses plain `wait()` instead of `waitpid(worker->pid, ...)`, so process reaping is order-agnostic and depends on all child exits being clean; sender/receiver mallocs abort the whole benchmark on failure; FIFO-like synchronization is minimal and assumes each worker writes exactly one ready byte.
- Study notes: the benchmark topology is fixed at 20 senders/20 receivers per group, with `num_groups` only scaling replication, not per-group fanout.
