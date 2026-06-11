# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_thresh_ctl_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_thresh_ctl_test.c`
Purpose: checks grouped events must agree on MMCRA threshold start/stop control bits. Important symbols/config: `EventCode_1..3` and grouped pass/fail expectations based on `thresh_ctl`. Integration role: constraint validation for another MMCRA-derived scheduling dimension. Risks/study notes: comments say “MMCR0: 48-55” while discussing MMCRA threshold control, so the code is more authoritative than the prose.
