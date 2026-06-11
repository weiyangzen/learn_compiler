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

## `sources/babeltrace/include/babeltrace2/trace-ir/field-location.h`

Purpose: MIP 1 field-link descriptor API. A `bt_field_location` names a path from a root scope to a target field using structure member names, enabling linked dynamic BLOB/array lengths and option/variant selectors in newer graphs.

Important symbols/configuration:
- `bt_field_location_scope` defines the four legal roots: packet context, event common context, event specific context, and event payload.
- `bt_field_location_create()` copies a root scope plus a non-empty array of string items.
- Introspection APIs are minimal: `bt_field_location_get_root_scope()`, `bt_field_location_get_item_count()`, `bt_field_location_get_item_by_index()`.
- Shared-object lifetime follows the standard Babeltrace pattern with `get_ref`, `put_ref`, and move/reset macros.
- The documented traversal algorithm is semantic, not just structural: items name structure members, but resolution may step through arrays, options, or variants based on the runtime current field.

Dependencies:
- No local includes beyond the umbrella guard and `extern "C"` boilerplate; relies on opaque declarations from the umbrella headers.
- The docs reference many field runtime accessors (`bt_field_structure_borrow_member_field_by_name_const()`, array/option/variant borrow APIs), showing that this type is consumed by runtime field navigation and by field-class link metadata.

Integration role:
- This is the MIP 1 replacement for `bt_field_path`. The key upgrade is member-name addressing instead of index-based addressing, which supports ambiguous/branching layouts better, especially through variants.
- Field-class APIs in `field-class.h` store and expose these locations for linked dynamic BLOBs/arrays and selector-driven option/variant classes.

Risks:
- MIP-gated: only valid for trace classes created in graphs with effective MIP 1.
- The item list must be interpreted against runtime field shape; a stale or mismatched location could fail logically even if the object itself is well-formed.
- Since items are strings, schema renames are ABI-significant for any producer/consumer code that constructs locations manually.

Study notes:
- Compared with `bt_field_path`, this API shifts from positional addressing to symbolic addressing. That is the main architectural change.
- The traversal description is worth studying alongside linked-field rules in `field-class.h`; together they define how selector/length indirections work under MIP 1.

## `sources/babeltrace/include/babeltrace2/trace-ir/field-path.h`

Purpose: legacy MIP 0 linked-field descriptor API. A `bt_field_path` identifies how to reach a linked length/selector field from a scope root using positional items rather than names.

Important symbols/configuration:
- `bt_field_path_scope` mirrors the same four root scopes as field locations.
- A field path is read-only from the public API here: root scope, item count, item lookup, and refcount helpers.
- `bt_field_path_item_type` has three traversal operations:
  - `BT_FIELD_PATH_ITEM_TYPE_INDEX` for structure-member index or selected variant option field.
  - `BT_FIELD_PATH_ITEM_TYPE_CURRENT_ARRAY_ELEMENT`.
  - `BT_FIELD_PATH_ITEM_TYPE_CURRENT_OPTION_CONTENT`.
- `bt_field_path_item_get_type()` and `bt_field_path_item_index_get_index()` expose item payload.
- There is no public constructor in this header; paths appear to be produced internally and borrowed from field classes once those classes are anchored into event/stream schemas.

Dependencies:
- Includes `<stdint.h>` and `<babeltrace2/types.h>`.
- Runtime lookup relies on field APIs referenced in docs: structure, array, option, and variant borrows.
- Closely paired with `field-class.h`, which exposes the only documented consumers of `bt_field_path`.

Integration role:
- This is the MIP 0 mechanism behind linked dynamic arrays, options, and variants. The path becomes available only after the dependent field class is placed under one of the top-level stream/event structure scopes, because only then can Babeltrace compute the relative route to the linked field.
- It forms a compatibility layer that newer code should conceptually replace with `bt_field_location`.

Risks:
- Explicitly MIP 0 only; using it in MIP 1-era code is the wrong abstraction.
- Path items are positional, so structure member reordering changes meaning. This is less robust than `bt_field_location`.
- The lookup algorithm depends on the runtime field containing the dependent field, especially for `CURRENT_ARRAY_ELEMENT`; misuse in custom consumers can easily select the wrong element context.

Study notes:
- The contrast with `field-location.h` is the key takeaway: field paths are index-driven and runtime-context-sensitive, while field locations are name-driven and more expressive.
- When studying Babeltrace schema evolution, treat `field_path` as the old compatibility API and `field_location` as the forward-looking one.
