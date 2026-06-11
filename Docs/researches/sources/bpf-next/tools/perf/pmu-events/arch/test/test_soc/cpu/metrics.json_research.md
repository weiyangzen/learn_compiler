# Research: sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/metrics.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/metrics.json`
- Purpose and symbols: Synthetic metric corpus for parser/expression testing. It includes simple metrics (`CPI`, `IPC`), escaped event names (`l1d\\-loads\\-misses`), helper functions (`max`, `d_ratio`), grouped metrics (`MetricGroup: "group1"`), and recursive/self-referential metrics (`M1`, `M2`, `M3`).
- Dependencies and integration: It depends on perf’s metric-expression language rather than a single PMU file, and likely exercises expansion of metric-to-metric references (`cache_miss_cycles` uses other metrics).
- Risks and study notes: `M1`/`M2` are mutually recursive and `M3` is self-recursive, so they look intentionally invalid or stress-oriented; any consumer must detect cycles. `CPI` depends on `IPC` being resolvable first, showing that metric ordering cannot be treated as evaluation order.
