# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_mmcra_sample_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_mmcra_sample_test.c`
Purpose: ensures grouped events with different MMCRA sampling bits cannot co-schedule. Important symbols/config: `EventCode_1..3` encode load-only/store-only sampling variants; leader plus sibling tests use `event_open_with_group()`. Integration role: regression guard for sampling-field compatibility in PMU scheduling. Risks/study notes: no extra platform gating beyond shared PMU support, so it assumes the field interpretation is stable across supported chips.
