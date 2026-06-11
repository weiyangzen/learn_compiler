# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_cond_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_cond_test.c`
Purpose: ISA 3.1-only validation of MMCRA `ifm` for conditional-branch BHRB sampling. Important symbols/config: `PERF_SAMPLE_BRANCH_COND` and expected `IFM_COND_BRANCH = 0x3`. Integration role: newer-platform branch-filter programming check. Risks/study notes: power9 intentionally lacks this mode, so the ISA gate is essential.
