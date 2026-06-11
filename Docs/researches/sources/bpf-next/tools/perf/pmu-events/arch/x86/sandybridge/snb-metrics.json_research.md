# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/snb-metrics.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/snb-metrics.json`
- Purpose: derived metric definitions for Sandy Bridge, ranging from residency/power and summary counters to full top-down microarchitecture analysis formulas.
- Important symbols/config: each metric defines `MetricName`, `MetricExpr`, `MetricGroup`, and often `MetricThreshold`; formulas reference symbolic events plus perf expression features like `if`, `min`, escaped event selectors, and `#SMT_on`/`#core_wide`/system constants.
- Dependencies/integration: tightly coupled to the raw event names from the other JSON files and to `metricgroups.json` for grouping; exposes ready-to-use performance diagnoses such as `tma_frontend_bound`, `tma_memory_bound`, `tma_dram_bound`, `tma_microcode_sequencer`, and summary metrics like IPC/GFLOPS.
- Risks/study notes: formulas are heuristic and architecture-specific, not ground truth. Small event renames or semantic changes elsewhere would break expressions; when studying, separate base “info” metrics from top-down L1/L2/L3 categories and note `NO_GROUP_EVENTS` constraints.
