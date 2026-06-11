# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/bhrb_filter_map_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/bhrb_filter_map_test.c`
Purpose: validates which `branch_sample_type` filters the Power BHRB implementation accepts on POWER9 vs POWER10/11. Important symbols/config: `bhrb_filter_map_valid_common`, `bhrb_filter_map_valid_p10`, `PERF_SAMPLE_BRANCH_*` bit loops, and a branch-stack sampling event based on raw `0x1001e`. Integration role: exercises perf’s branch-stack filter validation path. Risks/study notes: it intentionally tests both single valid filters and an invalid combination of two valid filters.
