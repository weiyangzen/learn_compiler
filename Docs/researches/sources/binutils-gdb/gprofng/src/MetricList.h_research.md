# Research: sources/binutils-gdb/gprofng/src/MetricList.h

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/MetricList.h`
Declares the `MetricList` API for metric selection, sort selection, lookup, serialization, and debug printing. The important state is the owned `Vector<Metric*>`, the `MetricType`, and the active sort reference index plus reverse flag.

It depends on `Metric`, `DerivedMetrics`, and base enum/type definitions, but the visible implementation uses `DerivedMetrics` only as a placeholder parameter. Study note: this API deliberately exposes both high-level command parsing and low-level list mutation (`append`, `put`, `get`), so callers can treat it as either a parser product or an editable model.
