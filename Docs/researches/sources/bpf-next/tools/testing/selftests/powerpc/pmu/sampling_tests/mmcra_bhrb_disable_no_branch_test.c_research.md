# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_disable_no_branch_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_disable_no_branch_test.c`
Purpose: verifies MMCRA `bhrb_disable` is set for non-branch samples on ISA 3.1. Important symbols/config: instruction sampling without `PERF_SAMPLE_BRANCH_STACK`, expected positive `get_mmcra_bhrb_disable()`. Integration role: tests that the kernel actively disables BHRB when not requested. Risks/study notes: complements the branch-enabled variant rather than duplicating it.
