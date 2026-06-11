# Research: sources/babeltrace/src/bindings/python/bt2/bt2/user_attributes.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/user_attributes.py`
- Purpose: mixins for objects that expose Babeltrace user attributes as map values.
- Important symbols: `_WithUserAttrsBase`, `_WithUserAttrsConst`, `_WithUserAttrs`, and `_set_user_attributes()`.
- Dependencies/integration: wraps borrowed user-attribute pointers as `bt2_value` map objects; many wrappers such as traces, streams, stream classes, and trace classes inherit from these mixins.
- Risks/study notes: mutable setter converts arbitrary Python values through `bt2_value.create_value()` and then insists on a map type, so non-map user attributes fail early in Python.
