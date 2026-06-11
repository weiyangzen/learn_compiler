# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cpu_event_vs_ebb_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cpu_event_vs_ebb_test.c`
Non-pinned variant of the previous conflict: a CPU event is active, but the child’s exclusive EBB should be able to force it off the PMU and run successfully. It uses the same pipe choreography; validation is weaker because the CPU event “may have run” and only the child’s success is required.
