# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_any_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_any_test.c`
Purpose: checks MMCRA `ifm` encoding for BHRB “any branch” sampling. Important symbols/config: instruction event `0x500fa`, `PERF_SAMPLE_BRANCH_STACK`, `branch_sample_type = PERF_SAMPLE_BRANCH_ANY`, and expected `IFM_ANY_BRANCH = 0x0`. Integration role: verifies branch-stack request bits become the expected MMCRA filter mode. Risks/study notes: depends on successful branch-stack support and sampled interrupt-reg availability.
