# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr1_sel_unit_cache_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr1_sel_unit_cache_test.c`
Purpose: validates MMCR1 `pmcxsel`, `unit`, and `cache` fields against a cache-miss event encoding. Important symbols/config: event `0x21c040`, sparse memory-touch workload, and three field comparisons against sampled `MMCR1`. Integration role: high-value end-to-end check of PMU programming for a realistic cache event. Risks/study notes: unlike most neighbors, it sets `sample_period = 1` to force quick overflow.
