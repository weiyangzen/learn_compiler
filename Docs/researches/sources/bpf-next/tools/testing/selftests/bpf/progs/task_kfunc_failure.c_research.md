# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_kfunc_failure.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_kfunc_failure.c`
Large negative verifier suite for task kfuncs. It covers untrusted pointers, frame-pointer misuse, unsafe program types, missing NULL checks, unreleased refs, releasing map-held kptrs, invalid `bpf_task_from_pid/vpid` usage, and `task->comm` access rules; the common dependency is `task_kfunc_common.h`, and the key role is encoding verifier policy as load-time expected failures.
