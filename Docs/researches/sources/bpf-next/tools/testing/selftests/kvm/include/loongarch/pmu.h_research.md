# Research: sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/pmu.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/pmu.h`
- Purpose: LoongArch PMU constants for CPUCFG6 feature discovery, CSR perf-counter registers, event encodings, expected test bounds, overflow detection, and PMU interrupt masking.
- Dependencies/integration: depends on `processor.h` CSR helpers; gives guest PMU tests the register map and event IDs needed to configure counters and validate interrupts. Risk/study: `EXPECTED_*`/`UPPER_BOUND` are heuristic thresholds for tests, not architectural guarantees.
