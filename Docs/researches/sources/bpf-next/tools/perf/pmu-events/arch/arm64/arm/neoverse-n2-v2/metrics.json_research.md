# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/metrics.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/metrics.json`
Purpose: N2-v2 metric catalog, including classic ratios plus topdown-style pseudo-metrics. Important configuration includes `#slots`, `strcmp_cpuid_str(...)` conditionals, named metrics like `ipc_rate`, `retired_rate`, and placeholder-like `ArchStdEvent` entries `backend_bound`, `frontend_bound`, `bad_speculation`, `retiring`. Integration is perf metric expression evaluation; key risks are denominator-zero cases, model-specific conditional logic, and mixed naming conventions (`MetricName` vs `ArchStdEvent` pseudo-metrics).
