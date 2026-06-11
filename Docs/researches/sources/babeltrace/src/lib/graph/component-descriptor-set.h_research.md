# Research: sources/babeltrace/src/lib/graph/component-descriptor-set.h

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/component-descriptor-set.h`
Defines `bt_component_descriptor_set_entry` and the owning `bt_component_descriptor_set` with three `GPtrArray` buckets. The header’s role is purely structural for the implementation and any internal graph-builder logic that wants type-segregated descriptors. Study note: entries own both `comp_cls` and `params`, so callers must not expect post-add mutability or transfer-free borrowing.
