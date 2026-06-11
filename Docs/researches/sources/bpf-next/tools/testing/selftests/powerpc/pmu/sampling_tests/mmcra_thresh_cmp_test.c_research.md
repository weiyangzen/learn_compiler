# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_thresh_cmp_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_thresh_cmp_test.c`
Purpose: end-to-end verification of sampled MMCRA threshold compare value, including POWER10+ `config1` encoding rules. Important symbols/config: `p9_EventCode`, `p10_EventCode`, `event.attr.config1 = 1000`, `get_thresh_cmp_val()`, and `get_mmcra_thd_cmp()`. Integration role: high-value bridge between raw-event/config1 inputs and sampled MMCRA state. Risks/study notes: explicitly skips compat mode because auxv/platform mismatches would make interpretation unreliable.
