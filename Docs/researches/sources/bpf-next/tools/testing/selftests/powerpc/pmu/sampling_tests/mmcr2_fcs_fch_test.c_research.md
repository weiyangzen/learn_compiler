# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr2_fcs_fch_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr2_fcs_fch_test.c`
Purpose: checks sampled MMCR2 freeze-control bits (`fcs` or `fch`) match privilege exclusion mode. Important symbols/config: SIGUSR2 handler inspects `MSR_HV`, event `0x1001e` with `exclude_kernel = 1`, and comparison against `get_mmcr2_fcs()/get_mmcr2_fch()`. Integration role: links userspace event modifiers to sampled MMCR2 state. Risks/study notes: outcome depends on whether the test is running in HV mode, which the signal handler infers dynamically.
