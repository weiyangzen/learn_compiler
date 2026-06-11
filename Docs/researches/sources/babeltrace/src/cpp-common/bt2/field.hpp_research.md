# Research: sources/babeltrace/src/cpp-common/bt2/field.hpp

Source group: `group-000012-b1f593924c86`
Grouped report: `Docs/researches/groups/group-000012-b1f593924c86_research.md`

## `sources/babeltrace/src/cpp-common/bt2/field.hpp`
- Purpose: runtime value wrapper hierarchy for `bt_field`, mirroring the field-class families and exposing typed get/set operations.
- Important symbols: `CommonField` with `classType()`, `cls()`, `isX()`, and `asX()`; typed wrappers for bool, bit array, integer, enumeration, real, string, blob, structure, array, option, and variant fields; `Labels` helper; `RawValueProxy` integration for scalar dereference syntax.
- Dependencies: depends directly on `field-class.hpp`, `BorrowedObject`, `OptionalBorrowedObject`, `bt2s::span`, `CStringView`, and `raw-value-proxy.hpp`.
- Integration role: this is the data-access companion to `field-class.hpp`. Component and iterator code can inspect or populate actual field values while still consulting the schema via `cls()`.
- Risks: many methods rely on the schema-derived type being correct and only assert in debug builds. Index/member access is unchecked. Variable-size mutations (`StringField`, dynamic blobs/arrays) can throw `MemoryError`. Option/variant state management is manual and must stay consistent with selector semantics from the field class.
- Study notes: a useful reading path is `CommonField` first, then one scalar wrapper, then one container wrapper, then option/variant handling. The wrapper pattern is very consistent across families.
