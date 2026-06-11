# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/metrics.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/metrics.json`
AmpereOneX metric library largely mirrors AmpereOne but adds cache demand/prefetch mix metrics and ASE scalar/vector mix metrics. Dependencies span architectural events, extra cache events, and implementation-defined stall/issue counters; risks include persistent scale-unit inconsistency (`100percent` strings versus raw ratios), topdown formulas that assume exact slot semantics, and a visible dependency on custom TLB stall events defined outside the architectural pipeline aliases.
