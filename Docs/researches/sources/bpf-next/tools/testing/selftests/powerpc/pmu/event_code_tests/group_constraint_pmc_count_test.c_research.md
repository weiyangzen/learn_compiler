# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_pmc_count_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_pmc_count_test.c`
Purpose: confirms a group cannot exceed the number of programmable PMCs 1-4. Important symbols/config: `events[5]` with one leader and four siblings, expecting the fourth sibling open to fail. Integration role: basic PMU scheduler capacity check. Risks/study notes: only siblings 1-3 are explicitly closed; leader/failed final sibling are left to process teardown.
