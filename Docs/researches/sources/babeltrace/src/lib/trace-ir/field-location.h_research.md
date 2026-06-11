# Research: sources/babeltrace/src/lib/trace-ir/field-location.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/field-location.h`
- Minimal internal definition of `struct bt_field_location`: object header, `scope`, and owned `items` array of strings.
- Integration role is purely as a shared refcounted reference target for MIP >= 1 selector/length links in field classes.
- Study note: unlike `bt_field_path`, items are string components, not typed path operations, so later resolution/serialization code must interpret names rather than index/current-element opcodes.
