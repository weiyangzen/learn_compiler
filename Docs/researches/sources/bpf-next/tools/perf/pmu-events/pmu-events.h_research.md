# Research: sources/bpf-next/tools/perf/pmu-events/pmu-events.h

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/pmu-events.h`
- Purpose: public ABI header for perf PMU event/metric tables and lookup iteration APIs.
- Important symbols: `enum aggr_mode_class`, `enum metric_event_groups`, `struct pmu_event`, `struct pmu_metric`, opaque table structs, iterator typedefs, lookup/iteration function declarations, `describe_metricgroup`.
- Dependencies: C consumers in perf plus generated C from `jevents.py`; types reference `struct perf_pmu`.
- Integration role: contract between generated PMU tables and perf runtime code.
- Risks: header declares `find_sys_metrics_table()` but the visible generator code does not emit an implementation for it; struct field ordering must stay aligned with `jevents.py` string packing/decompression.
- Study notes: field order is ABI-relevant because generated compact strings are decoded positionally.
