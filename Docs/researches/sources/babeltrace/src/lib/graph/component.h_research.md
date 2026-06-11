# Research: sources/babeltrace/src/lib/graph/component.h

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/component.h`
Defines the base `bt_component` layout: refcounted object, bound class, name, log level, opaque user data, weak port arrays, destroy listeners, and `initialized` state. It also declares the generic create/borrow/add-port helpers that concrete source/filter/sink wrappers reuse, making this the shared ABI between graph orchestration and component-class callbacks. Study note: `bt_component_borrow_graph()` is just parent lookup, so graph membership is represented through the object hierarchy rather than a separate field.
