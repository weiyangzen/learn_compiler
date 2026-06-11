# Research: sources/bpf-next/tools/perf/bench/sched-pipe.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/bench/sched-pipe.c`
- Purpose: ping-pong benchmark for two execution contexts exchanging integers over two pipes, optionally nonblocking and/or thread-based.
- Important symbols: `loops`, `threaded`, `nonblocking`, `cgrp_names/cgrps`; `parse_two_cgroups()` parses `SEND,RECV`; `enter_cgroup()` writes PID/TID into cgroup control files; `read_pipe()` optionally waits via epoll; `worker_thread()` performs the write/read loop.
- Dependencies: `pipe2`, `epoll`, pthreads, fork/wait, cgroup helpers from `util/cgroup.h` and `api/fs/fs.h`, perf bench formatting globals.
- Integration role: `perf bench sched pipe`; also doubles as a small cgroup-placement test path for sender/receiver isolation.
- Risks: cgroup setup failures are converted into quiet early return (`return 0`) after cleanup, so benchmark failure can look like success; epoll fd created in `worker_thread()` is never closed; thread/process naming is slightly misleading because `worker_thread()` is reused in both modes.
- Study notes: in process mode the parent runs one endpoint inline and the child runs the other, so only one extra process is created.
