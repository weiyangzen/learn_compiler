# Research: sources/binutils-gdb/gprofng/src/DerivedMetrics.h

Source group: `group-000466-5a4ce8440853`
Grouped report: `Docs/researches/groups/group-000466-5a4ce8440853_research.md`

## `sources/binutils-gdb/gprofng/src/DerivedMetrics.h`
- **Purpose:** Declares the `DerivedMetrics` container and evaluation API.
- **Important symbols/configuration:** `add_definition`, `construct_map`, `eval_one_item`, `eval`, `fill_dependencies`, `get_dependencies`, and `items` (`Vector<definition*>`).
- **Dependencies:** `BaseMetric.h`, `Metric.h`, plus `Vector` transitively.
- **Integration role:** Public interface consumed by metric-list and histogram-building code when derived metrics are enabled.
- **Risks:** The opaque `definition` forward declaration hides a nontrivial internal representation; callers only see raw pointers and integer maps.
- **Study notes:** This header is small because most semantics live in `DerivedMetrics.cc`; the key concept is that derived metrics are predeclared formulas, not ad hoc parsed user expressions.
