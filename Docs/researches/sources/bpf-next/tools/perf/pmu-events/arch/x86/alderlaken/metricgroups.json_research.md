# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/metricgroups.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/metricgroups.json`
Maps metric-group names to human-readable descriptions. Important symbols are group keys such as `TopdownL1`, `TopdownL2`, `TopdownL3`, `Power`, `Ifetch`, `load_store_bound`, and the `tma_*_group` families. It integrates by providing the vocabulary referenced in `MetricGroup`, `DefaultMetricgroupName`, and `MetricgroupNoGroup` fields in `adln-metrics.json`. Risks are mostly naming consistency: a typo or missing group name would not change hardware meaning but would degrade organization and discoverability in perf tooling. Study notes: this file is schema-like metadata, not hardware config, but it is still part of the metric interface.
