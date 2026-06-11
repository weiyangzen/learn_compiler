# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/multi_counter_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/multi_counter_test.c`
Runs six grouped EBB events simultaneously, enables all six PMCs in the handler, and spins until multiple overflows occur. Integration uses group `PERF_EVENT_IOC_ENABLE`; the test’s main role is validating multi-counter save/restore and grouped EBB scheduling.
