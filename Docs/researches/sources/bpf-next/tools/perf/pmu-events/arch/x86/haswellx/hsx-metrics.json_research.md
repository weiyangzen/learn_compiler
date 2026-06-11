# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/hsx-metrics.json

Source group: `group-004490-81e953d24213`
Grouped report: `Docs/researches/groups/group-004490-81e953d24213_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/hsx-metrics.json`
- Purpose: declarative derived-metric catalog for Haswell-X in `perf`, spanning power, cache/TLB, memory/NUMA, uncore bandwidth, and a large Top-Down Microarchitecture Analysis (`tma_*`) hierarchy.
- Important symbols/config: each object is driven by `MetricName` + `MetricExpr`; grouping uses `MetricGroup` with semicolon-separated tags; `ScaleUnit`, `MetricThreshold`, `MetricConstraint`, `PublicDescription`, and occasional `MetricgroupNoGroup` refine presentation and scheduling.
- Dependencies: expressions reference raw PMU events from sibling event tables (`INST_RETIRED.ANY`, `BR_MISP_RETIRED.*`, `OFFCORE_RESPONSE.*`, `UNC_M_CAS_COUNT.*`, `UOPS_*`, `RESOURCE_STALLS.*`), MSR/cstate sources (`msr@tsc@`, `msr@aperf@`, `power@energy-pkg@`), uncore PMUs (`cbox@...`, `UNC_C_*`), and perf pseudo-variables like `duration_time`, `#SMT_on`, `#num_packages`, `#num_cores`.
- Integration role: this is the analysis layer on top of raw events; `perf stat -M` style consumers can expose high-level metrics and Topdown breakdowns without hardcoding formulas in C.
- Risks: formulas are architecture-specific and often domain-mixed (core + uncore + MSR), so missing PMUs or bad multiplexing can distort results; several expressions divide by other counters and rely on perf’s expression engine to avoid bad zero-denominator behavior; `NO_GROUP_EVENTS` and `NO_GROUP_EVENTS_SMT` constraints indicate scheduling fragility; metadata spelling is not fully uniform (`MetricgroupNoGroup` vs `MetricGroup`).
- Study notes: `tma_info_*` metrics act as reusable base terms; `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, and `tma_retiring` are the L1 roots; many later metrics are simple decompositions of those roots plus heuristics tied to specific Haswell ports, cache levels, and snoop paths.
