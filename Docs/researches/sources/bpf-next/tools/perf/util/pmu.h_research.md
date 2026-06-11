# Research: sources/bpf-next/tools/perf/util/pmu.h

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/pmu.h`
Public PMU interface and data model for the util layer. Key types are `struct perf_pmu`, `struct perf_pmu_format`, `struct perf_pmu_caps`, `struct perf_pmu_info`, and `struct pmu_event_info`; the header also defines PMU type ranges (`PERF_PMU_TYPE_*`) and format-slot constants (`PERF_PMU_FORMAT_VALUE_CONFIG*`). It exposes the main discovery, matching, config-packing, enumeration, and sysfs helper APIs used across perf. Integration role: this is the contract shared by PMU discovery (`pmus.c`), printing (`print-events.c`), parsers, and architecture-specific PMU code. Study notes: the structure comments are unusually informative and map directly to sysfs files; pay attention to lazy/derived state fields like `sysfs_aliases_loaded`, `cpu_aliases_added`, `config_masks_computed`, and `missing_features`.
