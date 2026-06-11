# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_kptr.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_kptr.c`
- Purpose: serial test suite for map-held kptr reference semantics, including success cases, release after RCU grace periods, and failure suite dispatch.
- Important symbols/config: `test_map_kptr_success()` runs several refcount-check programs, then optionally mutates/deletes many map types and decrements `skel->data->ref` to observe release paths; `kern_sync_rcu_tasks_trace()` triggers an auxiliary program to wait for `rcu_tasks_trace`; `wait_for_map_release()` polls a `count_ref` program until refcount stabilizes.
- Dependencies/integration: relies on `map_kptr*.skel.h`, `rcu_tasks_trace_gp.skel.h`, packet-based test runs, and both regular RCU and `rcu_tasks_trace`.
- Risks/study notes: lifetime/refcount assertions are subtle and timing-sensitive; this is a core study file for understanding how map element deletion and deferred free interact with referenced kernel objects.
