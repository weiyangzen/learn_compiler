# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_pmccext_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_pmccext_test.c`
Purpose: checks MMCR0 `pmccext` on ISA 3.1 systems for a PMC4 sampling event. Important symbols/config: ISA 3.1 gate, event `0x4001e`, and `get_mmcr0_pmccext()`. Integration role: POWER10+ MMCR0 extension-bit coverage. Risks/study notes: platform-gated, so older systems get no coverage here.
