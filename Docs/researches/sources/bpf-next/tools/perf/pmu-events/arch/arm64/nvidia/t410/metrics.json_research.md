# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/metrics.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/metrics.json`
This is the main T410 derived-metric catalog, spanning topdown slots/cycles, backend/frontend subcauses, branch effectiveness, MPKI, cache/TLB miss and prefetcher-effectiveness metrics, FP/SVE mix, SMT residency, and bandwidth. It depends on many sibling event files plus other derived metrics, and some formulas reference names not visible in this subset such as `STALL_SLOT_FRONTEND_WITHOUT_MISPRED`, `SVE_PRED_EMPTY_SPEC`, and `SVE_PRED_FULL_SPEC`. Risks are missing-dependency sensitivity, divide-by-zero hazards, and a few group-label oddities (for example L1D/L1I prefetch-effectiveness group names look swapped), so generated metric validation is important.
