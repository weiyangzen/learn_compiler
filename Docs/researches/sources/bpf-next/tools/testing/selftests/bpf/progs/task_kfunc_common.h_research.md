# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_kfunc_common.h

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_kfunc_common.h`
Shared support header for task-kfunc selftests. It declares the `__tasks_kfunc_map` kptr map, task-related kfunc prototypes, and helpers `tasks_kfunc_map_value_lookup()`/`tasks_kfunc_map_insert()` that acquire a task, store it with `bpf_kptr_xchg()`, and manage cleanup; the main study point is safe map-backed kptr ownership transfer.
