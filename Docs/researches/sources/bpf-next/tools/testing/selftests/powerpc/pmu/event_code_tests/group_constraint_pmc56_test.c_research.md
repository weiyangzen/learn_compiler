# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_pmc56_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_pmc56_test.c`
Purpose: validates PMC5/PMC6 raw-event restrictions, especially that PMC5/6 events cannot carry unrelated qualifier bits. Important symbols/config: direct opens of invalid encodings like `0x2500fa`, `0x2600f4`, `0x501e0`, `0x35340500fa`. Integration role: covers kernel-side validation of special-purpose counters 5/6. Risks/study notes: this is rejection-only coverage; it does not prove the valid base cases work.
