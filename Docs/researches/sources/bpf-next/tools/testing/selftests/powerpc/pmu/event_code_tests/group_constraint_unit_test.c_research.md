# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_unit_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_unit_test.c`
Purpose: validates the POWER9-era rule that unit values 6-9 require one group member on PMC4. Important symbols/config: `EventCode_1` (PMC2), `EventCode_2` (PMC4), `EventCode_3` (unit/L2 miss sibling), and skip on ISA 3.1. Integration role: tests non-trivial cross-event unit/PMC scheduling rules. Risks/study notes: it groups a sibling with `events[0].fd` even though `events[0]` is expected to fail opening, so the “group” case can degenerate into a non-group open.
