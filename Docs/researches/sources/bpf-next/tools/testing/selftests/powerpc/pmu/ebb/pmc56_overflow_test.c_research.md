# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/pmc56_overflow_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/pmc56_overflow_test.c`
Confirms unused PMC5/PMC6 stay frozen when the active EBB event is on PMC2 and kernel `FC56` logic should suppress stray counting: the handler checks whether PMC5/6 reached overflow and counts that as failure. It is a focused regression on secondary-counter gating.
