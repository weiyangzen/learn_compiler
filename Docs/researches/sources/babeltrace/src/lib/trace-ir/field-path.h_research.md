# Research: sources/babeltrace/src/lib/trace-ir/field-path.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/field-path.h`
- Declares `struct bt_field_path_item` and `struct bt_field_path`, plus inline mutation/access helpers for append/remove/borrow and a local enum-to-string formatter.
- Integration role: the resolver builds these incrementally while traversing field-class graphs.
- Important detail: `bt_field_path_item_type_string()` handles `INDEX` and `CURRENT_ARRAY_ELEMENT`, but not `CURRENT_OPTION_CONTENT`, which resolver code uses; option-content items would stringify as `"(unknown)"`.
- Study note: path items are typed navigation operations, which makes them more structural than `field_location`’s string segments and explains why MIP 0 resolver logic can reason about arrays/options directly.
