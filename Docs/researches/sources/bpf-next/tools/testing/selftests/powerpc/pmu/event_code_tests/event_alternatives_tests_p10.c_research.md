# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/event_alternatives_tests_p10.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/event_alternatives_tests_p10.c`
Purpose: checks POWER10/11 PMU event-alternative scheduling in grouped events. Important symbols/config: raw event constants `EventCode_1..4`, leader events `0x0001e` and `0x00002`, and grouped opens via `event_open_with_group()`. Integration role: validates that PMU driver remaps alternative encodings onto different PMCs so otherwise conflicting groups can schedule. Risks/study notes: comments mention alternative encodings as the expected kernel behavior; failures likely indicate scheduler/PMU table regressions, not test logic.
