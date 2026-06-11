# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/event_alternatives_tests_p9.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/event_alternatives_tests_p9.c`
Purpose: POWER9 variant of alternative-event scheduling validation. Important symbols/config: tests leaders `PM_RUN_CYC_ALT`, `PM_INST_DISP`, `PM_BR_2PATH`, `PM_LD_MISS_L1`, `PM_RUN_INST_CMPL_ALT` against sibling raw codes that would otherwise conflict on the same PMC. Integration role: exercises driver alternative tables one case at a time. Risks/study notes: tightly coupled to exact alternative mappings documented in comments; if mappings change intentionally, test expectations must be updated.
