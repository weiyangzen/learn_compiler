# Research: sources/babeltrace/src/lib/graph/component-class-sink-simple.c

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/component-class-sink-simple.c`
Provides a lazily-created singleton sink component class named `"simple-sink"` that adapts user callbacks (`init_func`, `consume_func`, `finalize_func`) into the normal sink class lifecycle. Important symbols are `simple_sink_data`, `simple_sink_init()`, `simple_sink_graph_is_configured()`, `simple_sink_consume()`, and `bt_component_class_sink_simple_borrow()`; it depends on sink/component APIs and `bt_message_iterator_create_from_sink_component()` to build the single `"in"` input-port iterator. Risks/study notes: the singleton is process-global and unsynchronized, `graph_is_configured` hard-fails if `"in"` is unconnected, and user callback statuses are passed through with warning-level error-cause logging on failures.
