# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_kfunc_success.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_kfunc_success.c`
Positive coverage for task kfuncs and ksym CO-RE resolution. It tests `bpf_ksym_exists()`, flavored ksym fallbacks, acquiring current/argument tasks, map exchange and recursive release behavior, `bpf_task_from_pid()`, `bpf_task_from_vpid()`, and trusted walked fields like `task->group_leader`; this is the main functional complement to `task_kfunc_failure.c`.
