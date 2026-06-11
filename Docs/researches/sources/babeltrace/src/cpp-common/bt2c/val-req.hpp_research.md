# Research: sources/babeltrace/src/cpp-common/bt2c/val-req.hpp

Source group: `group-000015-fe203a7ae47d`
Grouped report: `Docs/researches/groups/group-000015-fe203a7ae47d_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/val-req.hpp`
Purpose: defines a generic schema-validation framework for JSON-like values, parameterized by a value type `ValT` and an operations shim `ValOpsT`.

Important symbols/configuration: core base `ValReq`; type enum `ValType`; concrete validators `ValHasTypeReq`, `AnyIntValReq`, `UIntValReq`, `SIntValReq`, `IntValInRangeReq`, `ScalarValInSetReq`, `ArrayValReq`, `ObjValPropReq`, and `ObjValReq`. Shared ownership is standardized via `using SP = std::shared_ptr<const ValReq>`. Validation errors use logging plus exception macros, and `TextLoc` is threaded through for diagnostics.

Dependencies: `logging.hpp`, `exc.hpp`, `text-loc.hpp`, STL containers/limits/optional-adjacent types, and `{fmt}`-style formatting functions used in error text.

Integration role: this is foundational infrastructure for multiple validation systems, explicitly called out for component parameters and JSON value requirements. It turns value-shape rules into composable trees with consistent error reporting.

Risks: the template contract for `ValOpsT` is large and strict. `AnyIntValReq::_validate()` directly calls `val.isUInt()/isSInt()` instead of going through `ValOpsT`, which weakens abstraction and means `ValT` must expose those methods. Several constructors document `min <= max` as a precondition but do not enforce it at runtime. Error handling assumes libbabeltrace2 thread-local error context is available.

Study notes: object validation is two-pass: first required-property presence, then per-property validation and unknown-property filtering. `ScalarValInSetReq` uses `std::set` specifically to make human-readable error lists deterministic.
