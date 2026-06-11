# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_local_storage_rcu_tasks_trace.sh

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_local_storage_rcu_tasks_trace.sh`
- Purpose: finds `rcu_tasks_trace_kthread` by name and launches the long-running `local-storage-tasks-trace` benchmark with fixed process count and quiet mode.
- Important symbols: `pgrep rcu_tasks_trace_kthread`, `./bench --nr_procs 15000 --kthread_pid ... -d 600 --quiet`.
- Dependencies/integration: depends on the kernel thread being named exactly as expected and on `./bench` in the current directory.
- Risks/study notes: if `pgrep` finds multiple PIDs, shell word-splitting could cause surprising behavior. The script does not source `run_common.sh`; it is a one-off launcher.
