# Research: sources/babeltrace/tests/bindings/python/bt2/test_query_executor.py

Source group: `group-000039-328eebae62e9`
Grouped report: `Docs/researches/groups/group-000039-328eebae62e9_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_query_executor.py`
- Purpose and role: tests `bt2.QueryExecutor` end to end: default interrupter, query param/value conversion, `method_obj` passing and lifetime, logging level, interruption aggregation, error mapping, and invalidation of the private query executor after callback return.
- Risks and study notes: the file distinguishes wrapped generic errors (`bt2._Error`) from pass-through control exceptions (`UnknownObject`, `TryAgain`), and it explicitly forbids Python `method_obj` for non-Python component classes, so it fixes both interop and lifetime semantics.
