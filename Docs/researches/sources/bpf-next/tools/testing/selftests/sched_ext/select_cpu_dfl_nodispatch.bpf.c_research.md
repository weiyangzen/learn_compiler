# Research: sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl_nodispatch.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl_nodispatch.bpf.c`
Purpose: validates `scx_bpf_select_cpu_dfl()` when direct dispatch is disabled and enqueue must honor a “force local” decision manually. Important symbols: task-storage `task_ctx_stor`, manual `__ksym` declaration of `scx_bpf_select_cpu_dfl`, `force_local` flag, `select_cpu_dfl_nodispatch_enqueue()`, and `init_task()` storage creation. Dependencies/integration: demonstrates carrying selection metadata from `select_cpu` into `enqueue`. Study note: unlike the previous test, `saw_local` should become true because enqueue performs the local insert.
