# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/task_event_vs_ebb_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/task_event_vs_ebb_test.c`
Non-pinned per-task conflict variant: a regular task event is attached to the child, then the child enables EBB and should succeed, implying the EBB can displace the task event. Validation is intentionally light because the displaced task event may or may not accumulate useful counts.
