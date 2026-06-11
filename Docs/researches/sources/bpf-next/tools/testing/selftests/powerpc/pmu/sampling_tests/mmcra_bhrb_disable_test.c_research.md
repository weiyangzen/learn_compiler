# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_disable_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_disable_test.c`
Purpose: verifies MMCRA `bhrb_disable` is clear when branch-stack sampling is requested. Important symbols/config: `PERF_SAMPLE_BRANCH_STACK` plus `PERF_SAMPLE_BRANCH_ANY`, negative assertion on `get_mmcra_bhrb_disable()`. Integration role: pairwise check with the no-branch test. Risks/study notes: useful for catching inverted bit handling.
