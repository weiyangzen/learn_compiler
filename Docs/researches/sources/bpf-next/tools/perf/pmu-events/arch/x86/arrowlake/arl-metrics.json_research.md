# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/arl-metrics.json

Source group: `group-004462-2dcdbd6156c0`
Grouped report: `Docs/researches/groups/group-004462-2dcdbd6156c0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/arl-metrics.json`
Purpose: large Arrow Lake metric database for `perf`, covering both hybrid core types and multiple abstraction levels: power/C-state residency, SMI accounting, Topdown Microarchitecture Analysis (TMA), bottleneck decomposition, instruction mix, cache/TLB/memory behavior, and uncore/package metrics.

Important symbols/configuration: beyond the common `MetricName`/`MetricExpr`/`MetricGroup`/`ScaleUnit`, this file relies heavily on `MetricThreshold`, `DefaultMetricgroupName`, `MetricgroupNoGroup`, `PublicDescription`, `MetricConstraint`, and `Unit`. The `Unit` field is central: `cpu_atom` metrics target E-cores and `cpu_core` metrics target P-cores, with expressions like `cpu_atom@EVENT@` and `cpu_core@EVENT@`. Expressions also consume `msr@...@`, `power@...@`, uncore events like `UNC_CLOCK.SOCKET`, and synthetic constants such as `#num_cpus_online` and `#num_dies`. Many formulas reference other metrics by name, so this file encodes a dependency graph of derived metrics, not just flat formulas.

Dependencies/integration role: it plugs into perf’s hybrid PMU support and metric resolver. The file supplies the default and drill-down metric hierarchy for Arrow Lake, including separate TMA trees for Atom and Core PMUs plus higher-level “bottleneck” rollups. It also depends on uncore, MSR, power, and topdown pseudo-events being available and named exactly as referenced.

Risks: metric-name reuse across units is intentional but fragile for consumers that assume global uniqueness; e.g. names like `tma_backend_bound`, `tma_frontend_bound`, and `tma_retiring` exist for both `cpu_atom` and `cpu_core`. The expressions are approximation-heavy (`roughly estimates`, `max(0, ...)`, heuristic weights like `13 * ...`, `78 * ...`), so these are interpretive diagnostics, not exact measurements. `MetricConstraint` values such as `NO_GROUP_EVENTS` and `NO_THRESHOLD_AND_NMI` signal collection/scheduling limitations. Because many metrics are layered on other derived metrics, any change in one base definition can ripple through large parts of the tree.

Study notes: read this as two intertwined catalogs. First, the `cpu_atom` block defines compact E-core topdown and info metrics. Then the much larger `cpu_core` block defines P-core L1-L6 TMA hierarchies, bottleneck rollups, cache/TLB/memory subtrees, and system-level summaries. The most important organizing idea is the TMA tree: L1 categories (`frontend_bound`, `backend_bound`, `bad_speculation`, `retiring`) feed progressively narrower L2/L3/L4+ diagnostics and then final “bottleneck” summaries.
