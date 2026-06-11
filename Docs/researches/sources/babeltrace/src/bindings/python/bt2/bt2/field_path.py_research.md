# Research: sources/babeltrace/src/bindings/python/bt2/bt2/field_path.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/field_path.py`
Purpose: wrapper for older field-path objects with typed path items rather than plain strings. Important symbols: `FieldPathScope`, `_FieldPathItem` subclasses (`_IndexFieldPathItem`, `_CurrentArrayElementFieldPathItem`, `_CurrentOptionContentFieldPathItem`), and `_FieldPathConst`. Dependencies/integration: shared-object view over `native_bt.field_path_*`; used by MIP 0 selectors/length references elsewhere. Risks/study notes: iteration materializes item wrapper objects lazily and asserts on unknown native item types instead of raising a recoverable Python exception.
