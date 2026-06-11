# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/metrics.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/metrics.json`
Derived metric library for AmpereOne: cache miss ratios/MPKI, operation mix, IPC/MIPS, stall rates, and a topdown-style hierarchy (`backend_bound`, `frontend_bound`, `retired_fraction`, `slots_lost_misspeculation_fraction`, L2/L3/L4 breakdowns). Dependencies span architectural events and `core-imp-def` events; visible risks are inconsistent `ScaleUnit` conventions, formulas that rely on errata-affected stall events, a semicolon embedded in `MetricName` (`Miss_Ratio;l1d_cache_read_miss`), and unit mixing in some topdown expressions.
