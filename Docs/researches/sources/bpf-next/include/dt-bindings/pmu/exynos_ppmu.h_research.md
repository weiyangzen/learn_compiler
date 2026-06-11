# Research: sources/bpf-next/include/dt-bindings/pmu/exynos_ppmu.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pmu/exynos_ppmu.h`
Purpose: Exynos PPMU event selector constants. Important symbols: read/write busy cycles, request/data counters, latency events, and v2-specific aliases like `PPMU_V2_RO_DATA_CNT`. Dependencies: none. Integration: DTS or PMU driver tables can use these event IDs when programming performance counters. Risks/study: v1 and v2 event numbers differ for some logically similar metrics; the mixed namespace is intentional and needs hardware-version awareness.
