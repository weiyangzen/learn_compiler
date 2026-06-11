# Research: sources/babeltrace/src/lib/graph/component-class-sink-simple.h

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/component-class-sink-simple.h`
Declares the callback bundle `struct simple_sink_init_method_data` and the singleton accessor `bt_component_class_sink_simple_borrow()`. Its integration role is narrow but important: `graph.c` uses it to implement the public “simple sink component” convenience API without creating a new class per sink instance. Study note: `user_data` lifetime is entirely external; this header only transports opaque pointers.
