# Research: sources/babeltrace/include/babeltrace2/trace-ir/field-class.h

Source group: `group-000005-0aaab7e2bb78`
Grouped report: `Docs/researches/groups/group-000005-0aaab7e2bb78_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/field-class.h`

Purpose: public C API for Babeltrace trace-IR field classes, covering the full metadata model for scalar and container fields plus linked-field semantics used by trace encoders/decoders. This header is both the type taxonomy and the constructor/property surface for `bt_field_class`.

Important symbols/configuration:
- `bt_field_class_type` is a 64-bit bitmask-style enum, not a simple dense enum. Abstract types such as `BT_FIELD_CLASS_TYPE_INTEGER`, `..._ENUMERATION`, `..._ARRAY`, `..._OPTION`, `..._VARIANT`, and `..._BLOB` are intended for `bt_field_class_type_is()`, while concrete types OR in parent bits.
- Common lifecycle and metadata APIs: `bt_field_class_get_type()`, `bt_field_class_type_is()`, user-attribute setters/borrowers, `bt_field_class_get_graph_mip_version()`, and refcount helpers/macros.
- Constructors and property APIs are grouped by class family: booleans, bit arrays, integers/enumerations, reals, strings, BLOBs, arrays, structures, options, and variants.
- Effective MIP version is a central compatibility switch. MIP 0 uses `bt_field_path`-based linking for dependent fields; MIP 1 adds `bt_field_location`, BLOB field classes, bit-array flags, integer value hints, unnamed variant options, and newer constructors.
- Many APIs freeze child field classes on successful composition, enforced via documented postconditions such as `@bt_post_success_frozen{...}`.

Dependencies:
- Includes `<stdint.h>`, `<stddef.h>`, and `<babeltrace2/types.h>`.
- Depends heavily on opaque types declared elsewhere: `bt_trace_class`, `bt_value`, `bt_field_location`, `bt_field_path`, integer range set types, and trace/event/stream classes mentioned in docs.
- C++ interop is supported with `extern "C"`; direct inclusion is blocked unless routed through `<babeltrace2/babeltrace.h>`.

Integration role:
- This is the main schema-definition API for trace IR. Callers create field-class graphs from a `bt_trace_class`, then attach top-level structure field classes to stream/event scopes. Linked-field rules let dynamic arrays/BLOBs, options, and variants reference earlier fields so sinks can encode lengths/selectors without duplication.
- The ABI surface is large and reference/borrow semantics matter: many APIs return borrowed pointers valid only until the owning field class is modified.

Risks:
- Type checks must use the inheritance-aware bitmask model; comparing enum values directly can misclassify derived types.
- MIP 0 vs MIP 1 constructor split is easy to misuse; several functions are explicitly version-gated.
- Linked-field validity is constrained by scope, ordering, and ancestry rules; violating them likely fails when the field class is attached to packet/event scopes.
- Borrowed arrays/labels/mappings/options become invalid after mutation or repeated calls that reuse internal scratch storage.
- A few visible doc/precondition inconsistencies are worth noting during study: references to `ranges` vs `index_ranges`, some copy/paste wording mismatches, a typoed parameter name `ŗanges`, and `@bt_post_success_frozen{selector_field_class}` appearing on a constructor that takes only a field location. These look documentation/annotation issues, but they matter if generating bindings from comments.

Study notes:
- Read this as three layers: type lattice, per-family constructors/properties, then linked-field semantics.
- The most ABI-relevant design choice is the abstract/concrete bitmask enum hierarchy; it encodes inheritance directly in constant values.
- For container composition, focus on the ownership/freeze model: child field classes remain separate shared objects, but successful embedding makes them immutable in practice.
