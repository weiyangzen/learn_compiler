# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/hw_cache_event_type_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/hw_cache_event_type_test.c`
Purpose: validates `PERF_TYPE_HW_CACHE` event triplets accepted/rejected by the Power PMU driver. Important symbols/config: four encoded cache triplets, one valid L1D read miss and three invalid cases (zero entry, `-1` entry, invalid result selector). Integration role: exercises the kernel’s hw-cache translation table rather than raw POWER event tables. Risks/study notes: skip on generic-compat PMU reflects that the mapping is platform-driver specific.
