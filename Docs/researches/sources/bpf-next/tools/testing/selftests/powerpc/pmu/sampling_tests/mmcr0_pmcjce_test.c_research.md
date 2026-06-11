# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_pmcjce_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_pmcjce_test.c`
Purpose: validates MMCR0 `pmcjce` is set for a PMC5 sampling event. Important symbols/config: event `0x500fa`, sampled `MMCR0`, and `get_mmcr0_pmcjce()`. Integration role: another single-bit MMCR0 regression test. Risks/study notes: structurally identical to nearby tests, so common-helper regressions can break many files at once.
