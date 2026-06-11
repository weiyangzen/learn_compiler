# Research: sources/babeltrace/src/lib/graph/component-source.h

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/component-source.h`
Defines `struct bt_component_source` as a plain wrapper over `bt_component` and declares `bt_component_source_create()`. It exists so source instances can participate in typed APIs and class-type assertions without duplicating shared component machinery. Study note: actual source behavior comes from the bound component class and message-iterator class, not this struct.
