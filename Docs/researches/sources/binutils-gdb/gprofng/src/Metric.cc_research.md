# Research: sources/binutils-gdb/gprofng/src/Metric.cc

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/Metric.cc`
Implements the display-layer wrapper around `BaseMetric`. The core responsibilities are subtype-specific naming in `set_subtype()`, visibility/value-style normalization (`get_vtype2`, `get_real_visbits`, `set_dmetrics_visbits`), command serialization (`get_mcmd`, `get_vis_str`), and legend layout in `legend_width()`.

The giant `switch` in `set_subtype()` is the visible mapping from metric enum kinds to localized names/abbreviations/units, so it is a maintenance hotspot tightly coupled to metric registration elsewhere. Risks: unexpected subtype combinations sometimes `abort()`, memory is manual for every display string, and legend formatting relies on fixed `MAX_LEN` buffers and hand-rolled wrapping logic.
