# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_repeat_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_repeat_test.c`
Purpose: verifies two grouped events cannot request the same PMC. Important symbols/config: `EventCode1` and `EventCode2`, leader on PMC2, same-code sibling expected fail, different-PMC sibling expected pass. Integration role: simple sanity check for duplicate-counter allocation rejection. Risks/study notes: relies on encoded PMC placement being stable in the driver’s event decoder.
