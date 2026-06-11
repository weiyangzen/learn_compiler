# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/local_storage_rcu_tasks_trace_bench.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/local_storage_rcu_tasks_trace_bench.c`
Purpose: benchmarks repeated task-storage create/delete while also timing RCU tasks-trace grace periods. `get_local()` touches and deletes task storage, while fentry programs on `rcu_tasks_trace_pregp_step` and `rcu_tasks_trace_postgp` track `gp_times`, `gp_hits`, and unexpected ordering. Risk focus is sequencing between those tracepoints and the workload.
