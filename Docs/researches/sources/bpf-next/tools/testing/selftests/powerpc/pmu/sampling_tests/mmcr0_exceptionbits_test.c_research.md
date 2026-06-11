# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_exceptionbits_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_exceptionbits_test.c`
Purpose: validates sampled MMCR0 state for exception-related bits `pmae` and `pmao`. Important symbols/config: PMC5 event `0x500fa`, interrupt-register capture, and assertions that `pmae` is clear while `pmao` is set. Integration role: verifies overflow-side MMCR0 state, not just event acceptance. Risks/study notes: same buffer-handling pattern and assumptions as neighboring sampling tests.
