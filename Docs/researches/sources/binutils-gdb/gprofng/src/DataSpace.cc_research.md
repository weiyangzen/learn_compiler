# Research: sources/binutils-gdb/gprofng/src/DataSpace.cc

Source group: `group-000464-3365febaddf6`
Grouped report: `Docs/researches/groups/group-000464-3365febaddf6_research.md`

## `sources/binutils-gdb/gprofng/src/DataSpace.cc`
- Purpose: computes dataspace histograms from hardware-profile events and builds structure-layout views.
- Important symbols: global `DOBJ_*` strings and `ABS_RT_CODES`/`ABS_PP_CODES` map unresolved-address conditions into synthetic objects; `get_hist_obj()` resolves an event to a cached `DataObject`, sometimes by walking callstack/module metadata; `compute_metrics()` aggregates event intervals into `Hist_data`; `get_layout_data()` expands aggregate objects into display rows with fillers/padding.
- Dependencies: broad integration with `DbeView`/`DataView`, `Experiment`, `Collection_params`, `CallStack`, `Function`, `Module`, `LoadObject`, `MetricList`, `Metric`, `Hist_data`, `Application`, and `DbeSession`.
- Integration role: this is the bridge from raw sampled hardware-address events to the reportable “data object” domain used by tables and GUI layouts.
- Risks: very high coupling; per-event linear scans over `mod->infoList` can be expensive; temporary filler/blank `DataObject`s are heap-allocated with ownership delegated indirectly to histogram items; mutable caching into `PROP_HWCDOBJ` changes `DataView` state during metric computation.
- Study notes: metric aggregation mode matters a lot: `ALL` rolls up through parents, `LAYOUT`/`DETAIL` also seed zero-metric children for structural completeness, and `SELF` only accumulates for the selected object/ancestor path.
