# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_fc56_pmc1ce_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_fc56_pmc1ce_test.c`
Purpose: checks MMCR0 `fc56` and `pmc1ce` when sampling a PMC1 event. Important symbols/config: event `0x1001e`, sampled interrupt regs, and `get_mmcr0_fc56()/get_mmcr0_pmc1ce()`. Integration role: field-specific validation of how the kernel programmed MMCR0 for a PMC1 sampling event. Risks/study notes: the test validates only sampled state after overflow, so a no-sample failure can hide programming bugs.
