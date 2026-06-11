# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_work_fail.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_work_fail.c`
Verifier-negative task-work suite. It checks map/value mismatch, stack-allocated `bpf_task_work`, NULL task-work pointer, and NULL map pointer; the annotated messages explicitly show the trusted-pointer and map-value invariants enforced by the helper.
