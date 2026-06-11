# Research: sources/babeltrace/src/bindings/python/bt2/bt2/query_executor.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/query_executor.py`
- Purpose: public Python query executor wrapper plus an internal private-query-executor proxy.
- Important symbols: `_QueryExecutorCommon`, `QueryExecutor`, `_PrivateQueryExecutor`. `QueryExecutor.__init__()` accepts either a component-class object or user component class type, converts params to a `bt2` value, validates Python method-data against `bt2_is_python_component_class()`, and keeps `_method_obj` alive.
- Dependencies/integration: wraps `bt_bt2_query_executor_create()` from the SWIG helper and native query APIs; `TraceCollectionMessageIterator` uses this for stream-intersection discovery.
- Risks/study notes: a Python `method_obj` is only valid for Python component classes. `_PrivateQueryExecutor` can be invalidated and then raises on use.
