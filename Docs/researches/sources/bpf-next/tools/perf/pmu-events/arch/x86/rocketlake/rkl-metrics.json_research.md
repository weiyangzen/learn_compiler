# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/rkl-metrics.json

Source group: `group-004515-fda8596730cb`
Grouped report: `Docs/researches/groups/group-004515-fda8596730cb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/rkl-metrics.json`
Purpose: Rocket Lake metric library, mostly topdown/TMA formulas plus power, SoC, SMT, memory, branch, FP, TSX, and residency summaries expressed in perf’s metric DSL.

Important symbols/configuration:
- Core top-level TMA metrics: `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`.
- Large hierarchy of derived bottlenecks: fetch, branch mispredicts, memory bandwidth/latency/TLB/synchronization, compute bound, microcode, ports, FP, branch mix, cache MPKI/bandwidth, OS/kernel, power, SMT, TSX.
- DSL features visible here: escaped event names (`topdown\\-fe\\-bound`), inline conditionals (`if #SMT_on else`), `has_event(...)`, `max/min`, threshold expressions, and `MetricConstraint: NO_GROUP_EVENTS`.
- Grouping metadata is substantial: `MetricGroup`, `DefaultMetricgroupName`, `MetricgroupNoGroup`, `ScaleUnit`, and thresholds drive presentation as much as formulas do.

Dependencies/integration role:
- Consumes raw events from the Rocket Lake event tables in this subset: `pipeline.json`, `other.json`, `virtual-memory.json`, `uncore-interconnect.json`, and `uncore-other.json`.
- This is the integration point where low-level PMU names become user-facing perf metrics; it effectively defines the Rocket Lake analysis vocabulary.

Risks:
- Many formulas assume availability of referenced events and helper metrics; missing events or unsupported uncore blocks can break groups or force multiplexing.
- Some expressions divide by sparse events without explicit guards, so low-count or zero-count cases depend on perf’s evaluator behavior.
- `NO_GROUP_EVENTS` marks formulas that are especially sensitive to grouping; collection accuracy can differ from simpler ratios.
- A few metrics depend on names not present in the shown subset, so local validation requires the rest of the Rocket Lake PMU catalog.

Study notes:
- The file is best read in layers: top-level TMA first, then level-2/3 decompositions, then info/diagnostic metrics.
- The explicit cross-links in `PublicDescription` are useful breadcrumbs for reconstructing the intended analysis tree.
- Power-license metrics tie directly back to `CORE_POWER.*`; memory synchronization and bandwidth metrics tie directly to OCR/uncore events.
