# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/task_event_pinned_vs_ebb_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/task_event_pinned_vs_ebb_test.c`
Per-task pinned event conflict test: a pinned task event is attached to the child before the child attempts EBB setup, so the EBB path should fail and return exit code `2`. Dependencies are per-task perf events and the shared `ebb_child()` protocol.
