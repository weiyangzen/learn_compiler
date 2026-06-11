# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cpu_event_pinned_vs_ebb_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cpu_event_pinned_vs_ebb_test.c`
Conflict test where a pinned CPU event is installed before a child tries to enable EBB; expected outcome is that the child fails its EBB enable/read path and exits with code `2`. Dependencies are CPU binding, interprocess pipe sync, and `event_open_with_cpu`; the study point is perf scheduler exclusivity arbitration.
