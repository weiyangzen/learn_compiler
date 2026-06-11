# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_cc56run_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_cc56run_test.c`
Purpose: samples an overflowing PMC5 event and checks MMCR0 `cc56run` was set. Important symbols/config: raw sampling event `0x500fa`, `sample_regs_intr = platform_extended_mask`, `event_sample_buf_mmap()`, `collect_samples()`, and `get_mmcr0_cc56run()`. Integration role: one of several field-specific MMCR0 verification tests. Risks/study notes: assumes at least one sample fits in a 1-page ring and never `munmap()`s the sample buffer.
