# Research: sources/babeltrace/src/cpp-common/bt2/field-class.hpp

Source group: `group-000012-b1f593924c86`
Grouped report: `Docs/researches/groups/group-000012-b1f593924c86_research.md`

## `sources/babeltrace/src/cpp-common/bt2/field-class.hpp`
- Purpose: the main schema/metadata wrapper hierarchy for libbabeltrace2 field classes, covering primitive, container, selector-driven, enumeration, blob, and variant/option forms.
- Important symbols: `FieldClassType`, `CommonFieldClass` with `isX()`/`asX()`/`userAttributes()`/`graphMipVersion()`, and many specialized wrappers such as `CommonBitArrayFieldClass`, `CommonIntegerFieldClass`, enumeration mapping wrappers, `CommonStructureFieldClass`, array/blob wrappers, option wrappers, and variant wrappers.
- Dependencies: extensive use of `BorrowedObject`, `BorrowedObjectIterator`, `OptionalBorrowedObject`, `SharedObject`, `CStringView`, `ConstFieldPath`, `ConstFieldLocation`, integer range sets, values, and `internal/utils.hpp` type-selection helpers.
- Integration role: this is the schema-definition and schema-introspection layer that higher-level trace/event/field code builds on. It also exposes builder-style mutation methods for mutable field-class handles.
- Risks: very template-dense and heavily reliant on debug assertions for type correctness; incorrect `asX()` usage can become a release-build footgun. Many mutators only treat memory exhaustion as recoverable and assert other statuses away. Visible correctness issue: `CommonEnumerationFieldClass` copy constructor and assignment operator recurse into themselves instead of delegating to the base wrapper implementation.
- Study notes: the base class gives the uniform API; every specialized class mostly adds one family’s C API. For selector-aware classes, note the distinction between older structural `FieldPath` and newer named `FieldLocation`.
