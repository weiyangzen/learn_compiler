# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_local_storage_rcu_tasks_trace.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_local_storage_rcu_tasks_trace.c`
- Purpose: stresses task-local-storage cleanup paths that depend on RCU Tasks Trace, while measuring grace-period latency and optional kernel-thread CPU ticks.
- Important symbols: CLI args `nr_procs` and `kthread_pid`, `MAX_SLEEP_PROCS`, `kthread_pid_ticks()`, `sleep_and_loop()`, `local_storage_tasks_trace_setup()`, `measure()`, and `bench_local_storage_tasks_trace`.
- Dependencies/integration: uses `local_storage_rcu_tasks_trace_bench.skel.h`, attaches three BPF programs (`get_local`, `pregp_step`, `postgp`), and optionally samples `/proc/<pid>/stat` for the RCU kthread.
- Risks/study notes: setup forks many long-lived sleeper processes and relies on `PR_SET_PDEATHSIG` to kill children if the runner dies. Report validity depends on `bss->unexpected` remaining false. There is also a small code smell: an extra `break;` in `parse_arg()` after `ARG_KTHREAD_PID`.
