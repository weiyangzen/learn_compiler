# Research: sources/babeltrace/src/cpp-common/bt2c/uuid.hpp

Source group: `group-000015-fe203a7ae47d`
Grouped report: `Docs/researches/groups/group-000015-fe203a7ae47d_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/uuid.hpp`
Purpose: provides a value type (`Uuid`) and non-owning view (`UuidView`) for 16-byte UUIDs, plus formatting support.

Important symbols/configuration: `UuidView` wraps a `const uint8_t*`, offers `str()`, comparisons via `bt_uuid_compare`, iteration, and `isNil()`. `Uuid` owns `std::array<Val, 16>`, can be built from raw bytes, string form, or a view, and can `generate()` via `bt_uuid_generate`. `format_as(const bt2c::Uuid&)` integrates with `{fmt}`.

Dependencies: `common/uuid.h` for `BT_UUID_LEN`, `BT_UUID_STR_LEN`, parse/format/compare/generate helpers, and `common/assert.h`.

Integration role: this is the typed UUID abstraction used by higher-level C++ code instead of raw `bt_uuid_t` buffers or raw strings.

Risks: constructors from `std::string_view` and raw pointer rely on preconditions plus `BT_ASSERT`; invalid UUID strings are debug-checked, not gracefully rejected in the constructor. `UuidView` lifetime is borrowed and must not outlive the underlying bytes.

Study notes: implicit conversion both ways is intentional, making APIs ergonomic but also easy to hide copies. Ordering and equality are delegated to the C UUID helpers, so semantics stay aligned with existing C code.
