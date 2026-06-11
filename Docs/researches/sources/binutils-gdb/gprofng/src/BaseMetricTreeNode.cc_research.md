# Research: sources/binutils-gdb/gprofng/src/BaseMetricTreeNode.cc

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/src/BaseMetricTreeNode.cc`
- Purpose: builds and maintains a tree of metric categories and registered concrete metrics for UI/report organization.
- Important symbols/config:
  - `build_basic_tree()` creates root categories for duration, heap, clock, HWC, sync, OMP, I/O, static, and “other”.
  - `register_metric()` either binds a metric to an existing logical node or creates a new child under an inferred category.
  - `get_nearest_registered_descendents()` / `get_all_registered_descendents()` traverse only registered/live branches.
- Dependencies/integration:
  - Uses `BaseMetric`, HWC descriptions, `Experiment`/`Metric` naming helpers, and `Vector`.
  - Category names/macros come from `BaseMetricTreeNode.h`.
- Integration role: presentation/navigation structure on top of `BaseMetric`; it groups metrics by profiling domain and composite relationships.
- Risks:
  - Classification is hard-coded in a large switch; new metric types require coordinated updates here.
  - Uses `assert(found != NULL)` after category inference, so tree/category drift becomes a hard failure in debug builds.
- Study notes: `register_metric()` is the key function because it encodes how raw metrics appear under user-facing categories.
