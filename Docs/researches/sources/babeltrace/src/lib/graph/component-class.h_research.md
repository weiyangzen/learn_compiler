# Research: sources/babeltrace/src/lib/graph/component-class.h

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/component-class.h`
Defines the in-memory representation of base component classes, source/filter/sink specializations, destroy listeners, and the `bt_component_class_has_message_iterator_class()` helper. It is the structural backbone used by `component.c`, `graph.c`, `error.c`, and descriptor sets to inspect type, callback tables, frozen state, and plugin ownership. Study note: source/filter embed `struct bt_component_class_with_iterator_class`, which explains the container casts throughout iterator creation and class teardown.
