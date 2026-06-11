# Research: sources/babeltrace/src/lib/graph/component-descriptor-set.c

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/component-descriptor-set.c`
Implements a typed container for prospective component instantiations, split into source/filter/sink descriptor arrays and storing `(component class, params, init_method_data)` entries. It depends on `bt_value` maps and component-class freezing/refcounting; integration-wise it preserves immutable class/params snapshots for later graph assembly. Risks/study notes: `init_method_data` is an untyped external pointer with no ownership policy, `NULL` params are normalized to an empty map, and insertion freezes both class and params, preventing later mutation.
