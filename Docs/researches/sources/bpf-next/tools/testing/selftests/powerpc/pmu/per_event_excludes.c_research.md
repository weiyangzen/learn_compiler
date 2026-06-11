# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/per_event_excludes.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/per_event_excludes.c`
Purpose: verifies per-event exclude flags can coexist inside a perf group and still run simultaneously. Important symbols/config: four hardware instruction events with different `exclude_{user,kernel,hv}` combinations, enabled via `prctl(PR_TASK_PERF_EVENTS_ENABLE)`, then read and compared. Integration role: tests a PMU feature that allows heterogeneous privilege filters within one group. Risks/study notes: the workload is just a big empty loop, so counts are not exact, but enabled/running equality and subset ordering are the real assertions.
