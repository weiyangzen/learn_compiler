# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/metrics.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/metrics.json`
This is the main derived-metric file for Neoverse V3, building topdown, cache/TLB, branch, FP, SVE, and mix metrics from other event files. Important symbols are named metrics like `ipc`, `branch_mpki`, `l1d_cache_miss_ratio`, plus synthetic topdown entries exposed via `ArchStdEvent` names such as `backend_bound`, `frontend_bound`, `bad_speculation`, and `retiring`; dependencies span `CPU_CYCLES`, `INST_RETIRED`, cache/TLB events, stall events, and speculative-operation events. It integrates as perf’s higher-level analysis layer, and the main risks are formula validity and denominator safety: many expressions divide by counters that can be zero, and several topdown formulas assume a 10-slot machine width via `10 * CPU_CYCLES`.
