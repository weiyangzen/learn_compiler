# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/metricgroups.json

Source group: `group-004497-e324b01994a1`
Grouped report: `Docs/researches/groups/group-004497-e324b01994a1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/metricgroups.json`
- Purpose: dictionary of human-readable descriptions for metric-group labels used by the Ivy Bridge metric catalog.
- Important symbols/config: keys include broad thematic groups (`Backend`, `Power`, `Summary`), topdown levels (`TopdownL1`..`TopdownL6`, `tma_L*_group`), and issue/category helper groups like `tma_issueBW`, `tma_fetch_latency_group`, `tma_store_bound_group`.
- Dependencies: directly supports `MetricGroup` strings in `ivb-metrics.json`; it is metadata for presentation and organization rather than PMU collection.
- Integration role: stabilizes grouping vocabulary so metrics can be rendered and navigated consistently in perf UIs or reports.
- Risks: naming is not fully normalized: both `MachineClears` and `Machine_Clears` appear, as do `MemoryBW` and `Memory_BW`, `MemoryLat` and `Memory_Lat`. Consumers need to preserve exact keys instead of assuming canonicalized group names.
- Study notes: treat this as a taxonomy file. It is useful for understanding the intended hierarchy and for spotting aliases/inconsistencies in group naming.
