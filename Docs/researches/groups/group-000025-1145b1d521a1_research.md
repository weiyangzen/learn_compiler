## `sources/babeltrace/src/lib/trace-ir/clock-class.h`
- Defines internal `struct bt_clock_class`: object header, MIP version, string metadata (`ns`, `name`, `uid`, `description`), frequency/precision/accuracy, epoch/custom-origin settings, UUID, cached `base_offset`, snapshot pool `cs_pool`, and `frozen`.
- Key integration points are `bt_clock_class_freeze`, `bt_clock_class_is_valid`, and inline `bt_clock_class_clock_value_from_ns_from_origin()`, which delegates conversion to `bt_common_clock_value_from_ns_from_origin()` and maps overflow to `BT_FUNC_STATUS_OVERFLOW_ERROR`.
- Dependencies are mostly core runtime pieces: object model, property helpers, UUID/common math, GLib allocation/types, and status codes; this header is the anchor for clock snapshots and stream-class default clock usage.
- Study notes/risk: `base_offset` is explicitly a cached acceleration field used by other APIs, so any setter changing frequency/offset must keep it coherent; the header shows multiple origin modes, including custom origin triplets, which likely affect serialization/ABI behavior.

## `sources/babeltrace/src/lib/trace-ir/clock-snapshot.c`
- Implements snapshot lifecycle: heap creation (`bt_clock_snapshot_new`), pooled creation (`bt_clock_snapshot_create`), destruction, recycling, and public getters for raw cycles, nanoseconds-from-origin, and borrowed clock class.
- Integration is tightly coupled to `bt_clock_class`: new/create both retain the class; `bt_clock_snapshot_new()` freezes the class; pooled reuse comes from `clock_class->cs_pool`.
- The recycle path is carefully ordered to avoid use-after-free: reset snapshot state first, move the class ref aside, null the embedded class pointer, recycle into the pool, then drop the class ref.
- Risk/study note: `bt_clock_snapshot_get_ns_from_origin()` trusts `ns_from_origin_overflows`; correctness depends on reset/set helpers in the header fully reinitializing overflow state on reuse.

## `sources/babeltrace/src/lib/trace-ir/clock-snapshot.h`
- Declares internal `struct bt_clock_snapshot`: object header, owning clock class, raw cycle value, cached nanoseconds-from-origin, overflow flag, and `is_set`.
- Inline helpers are the main behavior surface: `bt_clock_snapshot_set()`, `bt_clock_snapshot_reset()`, `set_ns_from_origin()`, and `bt_clock_snapshot_set_raw_value()`.
- Dependencies are `clock-class.h` plus `utils.h`, specifically `bt_util_ns_from_origin_clock_class()` for cached conversion.
- Risk/study note: `set_ns_from_origin()` only sets `ns_from_origin_overflows = true` on failure and never clears it on success; combined with recycle/reset only clearing `is_set`, pooled snapshots can retain a stale overflow flag across reuse.

## `sources/babeltrace/src/lib/trace-ir/event-class.c`
- Implements event-class construction, metadata setters/getters, field-class attachment, freezing, user-attribute management, and refcount helpers.
- Important symbols: `create_event_class_with_id()`, `event_class_id_is_unique()`, `bt_event_class_set_specific_context_field_class()`, `bt_event_class_set_payload_field_class()`, and `_bt_event_class_freeze()`. Both field-class setters resolve cross-references via `bt_resolve_field_paths()`, then mark the structure as a scope root and freeze it.
- Dependencies span stream classes, field classes, value maps, object pools, and field-path resolution. Each event class owns an `event_pool` used by event recycling code.
- Risks/study notes: lifecycle code explicitly clears `scope`/`event_class` back-pointers before dropping field-class refs, so that relationship is important for safe teardown; `bt_event_class_create_with_id()` lacks an obvious explicit non-null precondition for `stream_class` before dereferencing its flags.

## `sources/babeltrace/src/lib/trace-ir/event-class.h`
- Internal layout for `struct bt_event_class`: specific-context/payload structure field classes, owned user-attributes map, namespace/name/uid, numeric ID, log-level property, EMF URI, event object pool, and `frozen`.
- `bt_event_class_freeze` is dev-only unless `BT_DEV_MODE` is enabled; `bt_event_class_borrow_stream_class_inline()` derives ownership via the parent object link.
- Integration role: this header binds event classes to streams, field classes, and pooled event allocation.
- Study note: the inline parent borrow makes the parent object relationship part of the ABI contract for many helpers in `event-class.c` and `event.c`.

## `sources/babeltrace/src/lib/trace-ir/event.c`
- Builds and tears down runtime event objects. `bt_event_new()` allocates an event and materializes fields from stream/event class field-class definitions for common context, specific context, and payload.
- `_bt_event_set_is_frozen()` recursively freezes/unfreezes child fields and propagates to the packet; destroy/borrow helpers expose class/stream/packet/field accessors.
- Dependencies are field creation/reset, packet, stream, and event-class internals. Integration is with pooled allocation from `event_class->event_pool` declared elsewhere.
- Risk/study note: runtime event correctness depends on class-attached field classes already being frozen and scope-marked; this file assumes those invariants rather than revalidating them.

## `sources/babeltrace/src/lib/trace-ir/event.h`
- Declares `struct bt_event`: object header, owned class/stream/optional packet refs, three optional structure fields, and a `frozen` flag.
- Inline helpers `bt_event_reset()` and `bt_event_recycle()` encode the pool-safe ref-drop order: stream/packet refs are released during reset, but the class ref is kept until after recycling because the pool lives on the class.
- Dev-mode helpers also unfreeze and reset child fields before reuse (`_bt_event_reset_dev_mode`), while production macros collapse to no-ops.
- Study note: this header captures the object-pool contract for events; any future permanent refs added to `struct bt_event` would need matching logic in reset/recycle.

## `sources/babeltrace/src/lib/trace-ir/field-class.c`
- Core implementation for trace IR schema objects: constructors/destructors and mutators for bit arrays, booleans, integers, enumerations, reals, structures, options, variants, arrays, strings, and BLOBs, plus user-attributes and freezing.
- Important patterns: `init_field_class()`, `append_named_field_class_to_container_field_class()`, `bt_field_class_struct_mark_scope_root()`, and `bt_resolve_field_paths()` integration for selector/length references. MIP version gates are pervasive: MIP 0 uses `bt_field_path` references, MIP >= 1 uses `bt_field_location`.
- Dependencies are broad: object/refcount framework, value maps, integer range sets, trace classes, field paths/locations, and common assertion/status helpers. Integration role is central: stream/event classes attach structure FCs here, while runtime `field.c` instantiates value objects from these schemas.
- Risks/study notes: `size_is_valid_for_enumeration_field_class()` is a TODO that always returns true, so shrinking an enum-backed integer range may not validate existing mappings; `set_named_field_class_user_attributes()` duplicates the non-null assert and does not visibly enforce “map value” like top-level FC setters do; several temporary label buffers (`label_buf`) are reused mutable scratch state, so callers should treat returned label arrays as ephemeral.

## `sources/babeltrace/src/lib/trace-ir/field-class.h`
- Declares the full internal schema graph: base `bt_field_class`, named container helpers, structure/array/option/variant/blob specializations, selector/length cross-reference storage, and scope-root back-pointers.
- Key configuration fields are `type`, `frozen`, `user_attributes`, `parent`, `index_in_parent`, `mip_version`, and weak `trace_class`; many higher-level invariants in `field-class.c` depend on these fields being kept consistent.
- Integration role: this is the internal ABI boundary between schema definition (`field-class.c`), runtime field instantiation (`field.c`), and cross-reference resolution (`resolve-field-path.c`).
- Study note: the header makes MIP transition explicit by supporting both path-based and location-based references in arrays/options/variants; the mixed ownership model (owned refs, weak back-pointers, parent/index metadata) is central to reasoning about teardown and validation.

## `sources/babeltrace/src/lib/trace-ir/field-location.c`
- Implements `bt_field_location`, the MIP >= 1 representation of a field reference as `(root scope, string item path)`.
- `bt_field_location_create()` enforces `trace_class` MIP >= 1 and `item_count >= 1`, allocates a refcounted object, and duplicates each item string into a `GPtrArray`; getters expose root scope and indexed items.
- Dependencies are light: object model, assertions, GLib arrays/strings, and the corresponding header. Integration is with modern option/variant/dynamic-array/blob field classes that store `const bt_field_location *`.
- Risk/study note: creation does not visibly validate individual `items[i]` values before `g_strdup()`, so null/invalid item components are not screened here.

## `sources/babeltrace/src/lib/trace-ir/field-location.h`
- Minimal internal definition of `struct bt_field_location`: object header, `scope`, and owned `items` array of strings.
- Integration role is purely as a shared refcounted reference target for MIP >= 1 selector/length links in field classes.
- Study note: unlike `bt_field_path`, items are string components, not typed path operations, so later resolution/serialization code must interpret names rather than index/current-element opcodes.

## `sources/babeltrace/src/lib/trace-ir/field-path.c`
- Implements `bt_field_path`, the older path-based cross-reference object: creation, destruction, scope/item count queries, indexed item borrowing, item-type querying, and refcount helpers.
- Dependencies are object/common/assert infra plus GLib `GArray`; integration is with MIP 0 option/variant/dynamic-array selector/length references and with `resolve-field-path.c`.
- Public getters are intentionally read-only; mutation helpers live inline in the header and are used by recursive path construction logic.
- Risk/study note: only index-item data has a dedicated getter; other item kinds are exposed by type only, so callers need type dispatch discipline.

## `sources/babeltrace/src/lib/trace-ir/field-path.h`
- Declares `struct bt_field_path_item` and `struct bt_field_path`, plus inline mutation/access helpers for append/remove/borrow and a local enum-to-string formatter.
- Integration role: the resolver builds these incrementally while traversing field-class graphs.
- Important detail: `bt_field_path_item_type_string()` handles `INDEX` and `CURRENT_ARRAY_ELEMENT`, but not `CURRENT_OPTION_CONTENT`, which resolver code uses; option-content items would stringify as `"(unknown)"`.
- Study note: path items are typed navigation operations, which makes them more structural than `field_location`’s string segments and explains why MIP 0 resolver logic can reason about arrays/options directly.

## `sources/babeltrace/src/lib/trace-ir/field.c`
- Runtime field-object factory and accessor layer. `bt_field_create()` dispatches on `bt_field_class_type`; per-type helpers allocate nested child fields for structures, arrays, options, and variants, and mutable storage for strings/BLOBs.
- Important symbols are the per-type `bt_field_methods` vtables, `bt_field_destroy()`, scalar setters/getters, dynamic array/blob resizing, structure/array/member borrowing, option selection, and variant selection APIs.
- Dependencies are the schema definitions in `field-class.h`, utility range checks, and the object/assert framework. Integration role: event and packet creation use this file to materialize actual data containers from field classes.
- Risks/study notes: `create_fields_from_named_field_classes()` logs `named_fc->name->str` on field-creation failure, but variant option names are documented as optional for MIP > 0, so that error path can dereference `NULL`; `bt_field_blob_get_data()` marks the field as set before caller writes bytes; dynamic array/blob objects grow backing storage but keep previously allocated child/data memory when logical length shrinks.

## `sources/babeltrace/src/lib/trace-ir/field.h`
- Declares the runtime field hierarchy: base `bt_field`, per-type storage structs, and the small vtable used for dev-mode reset/frozen/is-set operations.
- Key state is `class`, `parent`, `index_in_array`, `is_set`, and `frozen`; structure fields additionally track scope-root ownership back to an event or packet.
- Dev-mode macros gate important semantics: in non-dev builds, `bt_field_is_set`, `bt_field_reset`, and `bt_field_set_single` become no-ops/defaults, so correctness checks are largely debug-time only.
- Study note: the split between schema (`field_class`) and runtime value container (`field`) is clean; array/structure/variant parentage mirrors the schema tree for traversal and diagnostics.

## `sources/babeltrace/src/lib/trace-ir/packet.c`
- Implements packet runtime objects: creation from a stream, pooled creation, freezing/reset/recycle, destruction, and borrowing of stream/context field.
- `bt_packet_new()` creates a shared object whose release function is `bt_packet_recycle`, retains the owning stream, and materializes a packet-context structure field if the stream class has one.
- Dependencies are stream/stream-class internals, field creation/reset, and object-pool behavior. Integration role is parallel to events: packets are stream-owned pooled runtime containers.
- Risk/study note: recycle ordering mirrors event/snapshot patterns and is critical because the pool is owned by the stream; any added packet-owned refs would need corresponding reset logic.

## `sources/babeltrace/src/lib/trace-ir/packet.h`
- Declares `struct bt_packet`: object header, optional packet-context structure field, owning stream, and `frozen`.
- Provides dev-mode freeze macro and declares `bt_packet_new`, `bt_packet_recycle`, and `bt_packet_destroy`.
- Integration role is straightforward: packet context is represented as a structure field rooted at `BT_FIELD_LOCATION_SCOPE_PACKET_CONTEXT`.
- Study note: there is no explicit packet-class type; packets are shaped entirely by the owning stream class.

## `sources/babeltrace/src/lib/trace-ir/resolve-field-path.c`
- Resolves schema cross-references by walking field-class graphs and constructing `bt_field_path` objects, then validating source-to-target relationships against structural rules.
- Important symbols: `find_field_class_recursive()`, `find_field_class_in_ctx()`, `resolve_field_path()`, and `bt_resolve_field_paths()`. The resolver handles option selector fields, dynamic-array length fields, and variant selector fields, then recurses through child schemas.
- Dependencies are field-class/path internals, object refs, and `bt_resolve_field_xref_context` root scopes. Integration role is essential for stream/event field-class setters before those schemas are frozen.
- Risks/study notes: several validation loops increment `src_i`/`tgt_i` both in the `for` clause and again inside the body, which appears to skip every other path item; `lca_to_target_has_struct_fc_only()` also compares `src_i != tgt_i`, a condition that is never true under the current loop shape, suggesting fragile or incorrect LCA validation.

## `sources/babeltrace/src/lib/trace-ir/resolve-field-path.h`
- Thin declaration header exposing `bt_resolve_field_paths()`.
- Depends only on `resolve-field-xref.h` and GLib headers; it is the public internal entry point used by stream/event/field-class setup code.
- Study note: all real behavior lives in `resolve-field-path.c`; this header exists mainly to decouple schema setters from resolver implementation details.

## `sources/babeltrace/src/lib/trace-ir/resolve-field-xref.h`
- Defines the resolver status enum as a thin aliasing layer over common function-status codes and declares `struct bt_resolve_field_xref_context`.
- The context names the four possible root structure field classes the resolver can search: packet context, event common context, event specific context, and event payload.
- Integration role: stream-class and event-class field-class setters build this context to validate selector/length references before schema freeze.
- Study note: the context is intentionally partial; unresolved roots are passed as `NULL`, so resolver behavior depends on which scopes are already installed.

## `sources/babeltrace/src/lib/trace-ir/stream-class.c`
- Implements stream-class construction, metadata/property setters/getters, event-class collection management, field-class attachment for packet/event common context, default clock assignment, support flags, freezing, user attributes, and refs.
- Important symbols: `create_stream_class_with_id()`, `bt_stream_class_set_packet_context_field_class()`, `bt_stream_class_set_event_common_context_field_class()`, and support toggles for packets/discarded events/discarded packets/default clock snapshots. Field-class setters resolve paths, mark structure roots, retain them, and freeze them.
- Dependencies include trace classes, event classes, field classes, clock classes, value maps, and resolver logic. Integration role is central: streams connect trace classes to event classes, packet schema, event common schema, and the default clock.
- Risks/study notes: support-flag setters encode nontrivial invariants (for example default clock snapshots require a default clock class, discarded packets require packet support); these preconditions are easy to break if future code mutates related fields directly instead of using the APIs.

## `sources/babeltrace/src/lib/trace-ir/stream-class.h`
- Internal layout for `struct bt_stream_class`: owned user attributes and string metadata, numeric ID, multiple support/configuration booleans, packet/event-common structure field classes, default clock class, event-class array, and `frozen`.
- `bt_stream_class_freeze` is dev-only outside `BT_DEV_MODE`; `bt_stream_class_borrow_trace_class_inline()` uses the parent-object relationship to recover the owning trace class.
- Integration role: this header is the schema-level hub for stream-related state consumed by event/packet runtime objects and event-class management.
- Study note: packet/discard/default-clock behavior is encoded as plain booleans here, so invariants are enforced procedurally in `stream-class.c`, not structurally in the type.
