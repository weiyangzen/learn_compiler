## `sources/babeltrace/src/ctf-writer/field-types.h`
- Purpose: internal schema backbone for CTF writer/common field types. It defines the shared base `bt_ctf_field_type_common`, per-kind layouts (integer, enum, float, struct, variant, array, sequence, string), and the method table used for freeze/validate/byte-order/copy/compare dispatch.
- Important symbols: `bt_ctf_field_type_common_methods`; `spec.writer.serialize_func` embedded in the base for writer-specific behavior; `BT_CTF_FIELD_TYPE_COMMON_STRUCTURE_FIELD_AT_INDEX` and `...VARIANT_CHOICE_AT_INDEX` for typed GLib array access; recursive APIs for initialize/destroy/validate/freeze/compare and for resolving sequence length / variant tag paths.
- Dependencies and role: depends on GLib containers/quarks, `object.h` refcounting, `clock-class.h`, `writer.h` metadata serialization context, and `field-path`-style relationships via setter/borrow APIs. `fields.c`, `resolve.c`, and stream/event validation use this surface heavily.
- Risks/study notes: invariants matter: `valid => frozen`, nested valid types are also frozen; integer types can carry `mapped_clock_class`, which later drives timestamp propagation; variant/sequence correctness depends on resolved `tag_ft`/`tag_field_path` or `length_field_path`; the `void *` writer hook is type-unsafe and relies on consistent casting.

## `sources/babeltrace/src/ctf-writer/field-wrapper.c`
- Purpose: allocates and reuses a tiny wrapper object whose only owned payload is `field`.
- Important symbols: `bt_ctf_field_wrapper_new()` allocates a unique `bt_ctf_object`; `bt_ctf_field_wrapper_destroy()` requires `field == NULL`; `bt_ctf_field_wrapper_create()` acquires a wrapper from `bt_ctf_object_pool`.
- Dependencies and role: uses GLib allocation, `object-pool.h`, `fields.h`, and the local logging layer. This is infrastructure for pooled field ownership rather than field logic itself.
- Risks/study notes: `bt_ctf_field_wrapper_create()` ignores its `ft` parameter and immediately asserts `field_wrapper->field`; that means pooled/new objects must already be populated elsewhere, or this path is inconsistent. The destroy log message says “Putting stream class.”, which looks stale and not wrapper-specific.

## `sources/babeltrace/src/ctf-writer/field-wrapper.h`
- Purpose: declares the wrapper type and its pool-facing lifecycle API.
- Important symbols: `struct bt_ctf_field_wrapper { struct bt_ctf_object base; struct bt_ctf_field_common *field; }`; `bt_ctf_field_wrapper_new`, `..._destroy`, `..._create`.
- Dependencies and role: pulls in `fields.h`, `object.h`, and `object-pool.h`; this is a thin declaration layer used by pooling code.
- Risks/study notes: ownership is explicit (`field` owned by wrapper), but the header does not describe when that pointer is initialized or cleared before recycle; users must infer that from pool conventions.

## `sources/babeltrace/src/ctf-writer/fields.c`
- Purpose: concrete CTF writer field implementation: creation, recursive initialization of compound fields, value access/mutation, validation/reset/freeze traversal, and binary serialization through `ctfser`.
- Important symbols: per-kind method tables (`bt_ctf_field_*_methods`), `field_create_funcs[]` dispatch by `BT_CTF_FIELD_TYPE_ID_*`, `bt_ctf_field_create()`, `bt_ctf_field_serialize_recursive()`, and serializers like `bt_ctf_field_integer_serialize()` and `bt_ctf_field_structure_serialize_recursive()`.
- Dependencies and role: depends on `fields.h`/`field-types.h`, `ctfser`, endian helpers, GLib containers, and object refcounting. This is the runtime counterpart to `field-types.h`: types describe layout, this file instantiates and writes payloads.
- Risks/study notes: `bt_ctf_field_variant_is_set_recursive()` returns early when the tag is set, without requiring the current payload field to be set, so “is set” can be overstated. `bt_ctf_field_variant_create()` does not check the return value of `bt_ctf_field_common_variant_initialize()`. Struct/array reset comments mention lazy allocation, but creation here eagerly allocates members for those kinds.

## `sources/babeltrace/src/ctf-writer/fields.h`
- Purpose: declares the common field object model and provides many inline helpers used by both writer code and shared logic.
- Important symbols: `struct bt_ctf_field_common` and per-kind common structs; assert macros such as `BT_CTF_ASSERT_PRE_CTF_FIELD_COMMON_HAS_TYPE_ID`; inline operations for sequence length management, struct/array/sequence/variant field access, string mutation, floating-point access, recursive finalize helpers, and range checks.
- Dependencies and role: ties together `field-types.h`, `object.h`, GLib, `ctfser`, and utility macros. `fields.c` relies on these inlines instead of reimplementing traversal and access patterns.
- Risks/study notes: the `BT_DEV_MODE` block is a major build-time switch. Without it, `bt_ctf_field_common_validate_recursive`, `...is_set_recursive`, `...reset_recursive`, and even `bt_ctf_field_common_set` become stubs/no-ops, so payload-set tracking and recursive checks depend on build configuration. `bt_ctf_field_common_sequence_set_length()` grows capacity but never shrinks the backing array; logical `length` is separate from `elements->len`.

## `sources/babeltrace/src/ctf-writer/functor.c`
- Purpose: single GLib callback that checks whether a searched pointer exists in an iteration.
- Important symbols: `value_exists(gpointer element, gpointer search_query)` sets `((struct bt_ctf_search_query *) search_query)->found = 1` on pointer equality.
- Dependencies and role: depends on GLib and `utils.h` for `struct bt_ctf_search_query`; used as a generic `g_ptr_array_foreach()`/similar search helper.
- Risks/study notes: comparison is identity-based only; no semantic comparison or null guarding is done here.

## `sources/babeltrace/src/ctf-writer/functor.h`
- Purpose: declaration for the `value_exists` callback.
- Important symbols: the lone function prototype plus the standard include guard.
- Dependencies and role: imports GLib and `common/macros.h`; this is a minimal helper header shared by callback users.
- Risks/study notes: the required shape of `search_query` is implicit and comes from `utils.h`, not this header.

## `sources/babeltrace/src/ctf-writer/logging.c`
- Purpose: instantiates the module-wide log level variable for the CTF writer subsystem.
- Important symbols: `BT_LOG_OUTPUT_LEVEL bt_lib_ctf_writer_log_level` and `BT_LOG_INIT_LOG_LEVEL(..., "BABELTRACE_CTF_WRITER_LOG_LEVEL")`.
- Dependencies and role: depends on `logging/log.h`; every writer file sets `BT_LOG_TAG` and includes `logging.h` to route through this log level.
- Risks/study notes: runtime behavior is configured by the `BABELTRACE_CTF_WRITER_LOG_LEVEL` environment variable.

## `sources/babeltrace/src/ctf-writer/logging.h`
- Purpose: shared logging include for this subsystem.
- Important symbols: `BT_LOG_OUTPUT_LEVEL bt_lib_ctf_writer_log_level` and `BT_LOG_LEVEL_EXTERN_SYMBOL(bt_lib_ctf_writer_log_level)`.
- Dependencies and role: wraps `logging/log.h` so each compilation unit can reuse the same output-level symbol.
- Risks/study notes: `BT_LOG_TAG` must be defined by callers before including this header if per-file tags are desired.

## `sources/babeltrace/src/ctf-writer/object-pool.c`
- Purpose: initializes and finalizes a generic recycled-object pool for short-lived, high-frequency allocations.
- Important symbols: `bt_ctf_object_pool_initialize()` sets callbacks and allocates `GPtrArray`; `bt_ctf_object_pool_finalize()` destroys only currently pooled objects (`size` entries) via the user destroy callback.
- Dependencies and role: uses GLib arrays and `object-pool.h`; writer-side pooling helpers like field wrappers build on this.
- Risks/study notes: pool correctness depends on caller discipline. The pool only owns recycled objects, not checked-out ones. Destroy callback return values are ignored even though the typedef returns `void *`.

## `sources/babeltrace/src/ctf-writer/object-pool.h`
- Purpose: defines the generic pool structure and the inline create/recycle fast paths.
- Important symbols: `struct bt_ctf_object_pool`, callback typedefs, `bt_ctf_object_pool_create_object()`, and `bt_ctf_object_pool_recycle_object()`.
- Dependencies and role: relies on GLib and `object.h`; this is generic infrastructure, not field-specific.
- Risks/study notes: recycled objects are not reinitialized except for `ref_count = 1`; callers must clear/reset owned references before recycle and restore object-specific state after checkout. Capacity is tracked separately from live recycled count (`size` vs `objects->len`).

## `sources/babeltrace/src/ctf-writer/object.c`
- Purpose: exported null-safe wrappers around the inline refcount primitives.
- Important symbols: `bt_ctf_object_get_ref()` and `bt_ctf_object_put_ref()`.
- Dependencies and role: thin public bridge over `object.h` for code that should not invoke the no-null-check inlines directly.
- Risks/study notes: behavior is intentionally minimal; lifetime semantics live almost entirely in `object.h`.

## `sources/babeltrace/src/ctf-writer/object.h`
- Purpose: core ownership/refcount framework for the writer subsystem, including optional parent/child lifetime coupling.
- Important symbols: `struct bt_ctf_object`; init variants (`init`, `init_shared`, `init_unique`, `init_shared_with_parent`); parent APIs (`set_parent`, `borrow_parent`, `get_parent`); refcount ops (`get_no_null_check`, `put_no_null_check`); `bt_ctf_object_with_parent_release_func()`.
- Dependencies and role: foundational header used by nearly every object type in this subset.
- Risks/study notes: parented shared objects can hit `ref_count == 0` while still reachable through a parent, and `bt_ctf_object_get_no_null_check()` contains explicit parent resurrection logic for that case. `spec_release_func` and `parent_is_owner_listener_func` make destruction order subtle; misuse can create hard-to-trace lifetime bugs.

## `sources/babeltrace/src/ctf-writer/resolve.c`
- Purpose: resolves dynamic field references for sequence lengths and variant tags across CTF scopes by turning path strings into `bt_ctf_field_path` objects and target field-type pointers.
- Important symbols: `resolve_context` with six root scopes, `type_stack`/`type_stack_frame`, `absolute_path_prefixes`, `pathstr_to_ptokens()`, `ptokens_to_field_path()`, `relative_ptokens_to_field_path()`, `validate_target_field_path()`, `resolve_sequence_or_variant_type()`, and `bt_ctf_resolve_types()`.
- Dependencies and role: depends on `field-types.h`, `field-path.h`, `values.h`, object refs, GLib lists/arrays, and visible scope enums from the public writer headers. This is the bridge between textual dynamic references and runtime-resolved schema links.
- Risks/study notes: environment references (`env.`) are explicitly unsupported here. Relative resolution forbids forward references within the same structural level and rejects ancestor/self targeting. Arrays/sequences use child index `-1` as a sentinel path entry, which is important when reading generated `field_path` objects.

## `sources/babeltrace/src/ctf-writer/resolve.h`
- Purpose: declaration surface for the resolver and its per-scope flags.
- Important symbols: `enum bt_ctf_resolve_flag` and `bt_ctf_resolve_types(...)`.
- Dependencies and role: includes both public and internal field-type headers plus `values.h`; callers pass the available scope roots and choose which ones to resolve.
- Risks/study notes: the contract explicitly assumes no shared references to sequence/variant field types across the provided roots, because resolving mutates those types in place rather than cloning them.

## `sources/babeltrace/src/ctf-writer/stream-class.c`
- Purpose: manages stream-class lifetime, default schema initialization, event-class membership, validation against trace/schema rules, clock-class consistency, and metadata serialization.
- Important symbols: `bt_ctf_stream_class_common_initialize/finalize/freeze`, `bt_ctf_stream_class_common_add_event_class()`, `init_event_header()`, `init_packet_context()`, `bt_ctf_stream_class_map_clock_class()`, `bt_ctf_stream_class_serialize()`, and the public create/get/set wrappers.
- Dependencies and role: depends on event-class/event/trace/clock/field-type validation, visitor support, writer helpers, and metadata serialization. This is the schema-level owner of stream defaults before stream instances exist.
- Risks/study notes: automatic event-ID assignment looks inconsistent: after setting the event class ID to `next_event_id`, the code increments `next_event_id` and then stores `*event_id = stream_class->next_event_id`, so the hash-table key may be off by one from the actual assigned ID. Clock mapping may replace specific integer field types with copied/mapped versions, so preexisting external refs to the old field type will not see the mapping change.

## `sources/babeltrace/src/ctf-writer/stream-class.h`
- Purpose: declares the common stream-class state plus inline accessors and mutators.
- Important symbols: `struct bt_ctf_stream_class_common` with name, event-class collections, IDs, default field types, `frozen`, `valid`, and `clock_class`; inline getters/setters for name/id/event-class access and packet/event context/header field types; writer-side `struct bt_ctf_stream_class`.
- Dependencies and role: depends on object, clock, validation, field types, and visitor types; it is the internal state contract used by `stream-class.c` and stream/event code.
- Risks/study notes: field-type setters enforce structure-only constraints for packet context, event header, and event context. Freezing is a hard mutability boundary checked by most setters. The `clock_class` comment is important: once frozen, the stream class converges toward a single recursively mapped clock class across its own and its event classes’ field types.

## `sources/babeltrace/src/ctf-writer/stream.c`
- Purpose: runtime stream implementation: create stream files, hold packet header/context and pending events, auto-populate known fields, derive timestamps from mapped clock fields, serialize packets, and flush them to disk.
- Important symbols: `bt_ctf_stream_common_initialize/finalize`, `bt_ctf_stream_create_with_id()`, `auto_populate_packet_header()`, `auto_populate_packet_context()`, `visit_field_update_clock_value()`, `bt_ctf_stream_append_event()`, `bt_ctf_stream_append_discarded_events()`, and `bt_ctf_stream_flush()`.
- Dependencies and role: depends on stream class, trace, writer, event/field APIs, `ctfser`, and clock mapping from field types. This is the main execution path that turns validated schema + field instances into CTF packet bytes.
- Risks/study notes: `auto_populate_event_header()` appears to gate timestamp auto-fill on `bt_ctf_field_get_type_id(id_field)` instead of `timestamp_field`, which can suppress or mis-handle timestamp population. `set_packet_context_packet_size()` unconditionally sets `packet_size`; unlike `content_size`, it does not tolerate a missing field even though later flush logic has a “no packet_size field” path. Packet flush is two-pass for packet context: serialize once, compute sizes/timestamps, seek back, rewrite packet context, then close the packet.

## `sources/babeltrace/src/ctf-writer/stream.h`
- Purpose: declares common stream state and the writer-specific `bt_ctf_stream` structure.
- Important symbols: `struct bt_ctf_stream_common` with base/id/class/name; inline accessors `bt_ctf_stream_common_borrow_class`, `...get_name`, `...get_id`; writer-side `struct bt_ctf_stream` with packet header/context fields, pending `events`, `ctfser`, flush count, discarded-events count, and `last_ts_end`.
- Dependencies and role: pulls in object/assert/precondition helpers and `ctfser`; used by `stream.c` as the internal instance layout.
- Risks/study notes: `last_ts_end` is persistent packet-to-packet state used by timestamp auto-population. `events` only tracks the current packet; `bt_ctf_stream_flush()` clears it after serialization.
