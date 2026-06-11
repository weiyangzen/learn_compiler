# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/bdx-metrics.json

Source group: `group-004470-8a529cd73520`
Grouped report: `Docs/researches/groups/group-004470-8a529cd73520_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/bdx-metrics.json`
Purpose: Broadwell Xeon metric catalog for `perf`, mixing simple derived ratios (`cpi`, cache/TLB MPIs, bandwidth) with a very large Topdown Microarchitecture Analysis (TMA) tree (`tma_*`). It defines user-facing metric names, formulas, units, groups, thresholds, and occasional public descriptions.

Important symbols/configuration:
- Core power/state metrics use pseudo-events like `cstate_core@...@`, `cstate_pkg@...@`, `msr@tsc@`, `msr@aperf@`, `msr@smi@`.
- Many formulas depend on built-in runtime variables such as `duration_time`, `#num_cores`, `#num_packages`, `#num_dies`, `#num_cpus_online`, `#SMT_on`, `#core_wide`, `#SYSTEM_TSC_FREQ`.
- TMA hierarchy roots are `tma_frontend_bound`, `tma_bad_speculation`, `tma_backend_bound`, `tma_retiring`; many later metrics are algebra over those.
- Grouping is dense and multi-tagged via `MetricGroup`; `MetricThreshold` encodes heuristic warning conditions.
- Formulas reference both core PMU events and uncore events, including `cbox@...@`, `UNC_M_*`, `UNC_Q_*`, `OFFCORE_RESPONSE.*`, `OFFCORE_REQUESTS_*`.

Dependencies:
- Depends heavily on event names defined in sibling BroadwellX event JSONs such as `cache.json`, `frontend.json`, `floating-point.json`, `memory.json`, and likely other architecture files not shown.
- Depends on `metricgroups.json` for semantic grouping labels.
- Offcore formulas rely on encoded offcore-response event variants defined in `cache.json` and `memory.json`.

Integration role:
- This is the semantic layer on top of raw PMU events: raw JSON event tables expose counters, while this file exposes analyst-facing KPIs and TMA drilldowns.
- It bridges core, uncore, SMT, NUMA, power, and TSX-related signals into consistent `perf stat`-style derived metrics.

Risks:
- Many expressions divide by event counts or derived totals; zero denominators are a real concern, although a few formulas guard with `if ... else`.
- Several metrics are approximation heuristics rather than exact measurements (`roughly estimates`, latency constants like `41`, `60`, `200`, `310`).
- SMT-sensitive formulas branch on `#SMT_on`; interpretation changes between per-thread and per-core domains.
- Some metric inputs rely on events with errata in other files, so derived metrics inherit those caveats.
- Offcore and uncore metrics can be limited by counter availability and grouping constraints such as `NO_GROUP_EVENTS` or `NO_GROUP_EVENTS_SMT`.

Study notes:
- Read this as a dependency graph, not a flat list: start with TMA L1 nodes, then L2/L3/L4 descendants.
- Separate “mechanical ratios” (`*_per_instr`, `*_bandwidth_*`) from “heuristic TMA” metrics.
- The `tma_info_*` metrics are infrastructure metrics reused by many higher-level formulas.
