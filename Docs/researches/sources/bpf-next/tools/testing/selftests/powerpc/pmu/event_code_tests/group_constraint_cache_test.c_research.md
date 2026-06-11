# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_cache_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_cache_test.c`
Purpose: verifies group scheduling rejects mismatched L1 cache-select qualifier bits. Important symbols/config: `EventCode_1..3`, leader/sibling grouped opens, and comment mapping to MMCR1 cache select bits. Integration role: covers kernel constraint logic across grouped raw events. Risks/study notes: the test assumes raw event encodings faithfully isolate cache-select differences; failures can stem from driver decode or scheduler constraint code.
