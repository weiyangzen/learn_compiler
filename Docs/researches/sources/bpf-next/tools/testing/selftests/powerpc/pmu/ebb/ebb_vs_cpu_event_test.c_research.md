# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_vs_cpu_event_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_vs_cpu_event_test.c`
Conflict test in the opposite order from `cpu_event_vs_ebb`: the child installs EBB first, then the parent tries to add a CPU event on the same bound CPU; expectation is that the EBB keeps priority and the CPU event does not fully run. The main metric is `enabled > running` for the CPU event.
