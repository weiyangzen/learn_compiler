# Research: sources/babeltrace/src/bindings/python/bt2/bt2/field_location.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/field_location.py`
Purpose: wrapper for MIP>=1 field-location objects that identify a root scope and a path of string items. Important symbols: `FieldLocationScope` and `_FieldLocationConst`. Dependencies/integration: simple shared-object over `native_bt.field_location_*` APIs. Risks/study notes: `__getitem__` bounds-checks only upper range and assumes integer-like input; negative indices are not supported as Python sequence sugar.
