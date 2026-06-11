# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_graph.i.hpp

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_graph.i.hpp`
- Purpose: SWIG bridge for graph listeners and `Graph.add_component()` helpers. It adapts native port-added callbacks into Python callables and normalizes Python `None` to native `NULL` for initialize-method data.
- Important symbols: `port_added_listener()`, the four typed listener adapters, `bt_bt2_graph_add_port_added_listener()`, and the three `bt_bt2_graph_add_*_component()` wrappers.
- Dependencies/integration: depends on SWIG pointer creation, Python C API, and Babeltrace graph listener registration APIs. One Python callback becomes four native listener registrations, returned as a 4-tuple of listener IDs.
- Risks/study notes: partial registration failure leaves cleanup to underlying APIs; on error the function returns `Py_None` rather than raising directly, so higher layers must treat that as failure.
