## `sources/babeltrace/src/ctf-writer/clock-class.c`
Purpose: implements mutable `bt_ctf_clock_class` state for CTF writer metadata clocks: name/description, frequency, precision, offsets, absolute flag, UUID, freeze, destroy, and deep compare.

Important symbols/configuration:
- `bt_ctf_clock_class_create(name, freq)` allocates and initializes defaults (`precision = 1`, `frequency = freq`).
- `bt_ctf_clock_class_is_valid()` only checks `clock_class && clock_class->name`.
- All setters enforce `!frozen` and mostly validate input.
- `validate_freq()` rejects `0` and `UINT64_MAX`.
- `bt_ctf_clock_class_compare()` compares all persisted properties.

Dependencies/integration:
- Uses GLib `GString`, Babeltrace shared object/refcount helpers, UUID helpers, identifier validation, and logging/assert macros.
- This is the underlying metadata model used by [`clock.c`](#sourcesbabeltracesrcctf-writerclockc) and by integer field types that map timestamps to a clock class in [`field-types.c`](#sourcesbabeltracesrcctf-writerfield-typesc).

Risks:
- `bt_ctf_clock_class_set_description()` overwrites `description` with `g_string_new()` without freeing an existing string first; repeated calls leak.
- `bt_ctf_clock_class_set_frequency()` returns success when `validate_freq()` fails because it falls through with `ret == 0`.
- `bt_ctf_clock_class_compare()` has a visible bug in description comparison: it compares `name->str` again instead of `description->str`, so differing descriptions can compare equal.
- `bt_ctf_clock_class_compare()` assumes `name` is non-NULL and dereferences directly; callers must only compare valid instances.

Study notes:
- Freeze is a hard mutability boundary once the clock class is attached elsewhere.
- The validity model is intentionally weak: “valid” means “named”, not fully semantically complete.
- Compare logic matters because mapped clock-class equality in field types depends on it.

## `sources/babeltrace/src/ctf-writer/clock-class.h`
Purpose: declares the concrete `bt_ctf_clock_class` layout and its internal API.

Important symbols/configuration:
- Struct fields: `name`, `description`, `frequency`, `precision`, `offset_s`, `offset`, `uuid`, `uuid_set`, `absolute`, `frozen`.
- `frozen` comment documents lifecycle: properties become immutable after adding the clock to a stream class.

Dependencies/integration:
- Pulls in GLib, UUID types, shared object base, and public writer types.
- Serves as the private companion to the public writer clock API wrapped by [`clock.c`](#sourcesbabeltracesrcctf-writerclockc).

Risks:
- Header exposes full mutable layout internally, so internal code can bypass setter invariants.
- No explicit invariant comments for required `name`/validity beyond the helper API.

Study notes:
- Distinguish “clock class” from runtime “clock”: this file defines the metadata class, not the ticking instance.

## `sources/babeltrace/src/ctf-writer/clock.c`
Purpose: implements the public writer `bt_ctf_clock` wrapper around a `bt_ctf_clock_class`, current value tracking, and clock-class metadata serialization.

Important symbols/configuration:
- `bt_ctf_clock_create(name)` creates a clock plus a default 1 GHz clock class for backward compatibility and auto-generates a UUID.
- Most getters/setters delegate directly to clock-class functions.
- `bt_ctf_clock_set_time()` converts nanoseconds to clock cycles based on class frequency and enforces monotonic updates.
- `bt_ctf_clock_class_serialize()` emits CTF metadata `clock { ... }`.

Dependencies/integration:
- Depends on `clock-class.*`, writer metadata context, object lifetime helpers, and UUID generation.
- Used by stream classes/events through shared clock-class semantics and metadata output.

Risks:
- `bt_ctf_clock_set_time()` uses floating-point conversion for non-1GHz clocks; that can lose precision for large timestamps.
- Serializer prints signed `offset_s`/`offset` with `PRIu64` even though fields are `int64_t`; negative values would format incorrectly and the type mismatch is unsafe.
- Serialization assumes `clock_class->name` exists and accesses `name->str` directly.

Study notes:
- The old writer API exposes a “clock” object, but most real metadata behavior lives in the clock class.
- Monotonicity is enforced at write time, not just metadata-definition time.

## `sources/babeltrace/src/ctf-writer/clock.h`
Purpose: declares the runtime writer clock object and internal helpers.

Important symbols/configuration:
- `struct bt_ctf_clock` contains `base`, `clock_class`, and current `value`.
- Internal helpers: `bt_ctf_clock_get_value()` and `bt_ctf_clock_class_serialize()`.

Dependencies/integration:
- Includes private clock-class definition and metadata-context forward declaration.
- Bridges public `<babeltrace2-ctf-writer/clock.h>` API with private writer internals.

Risks:
- Runtime state is minimal; correctness mostly depends on clock-class invariants and external synchronization.
- `value` is `uint64_t` while some APIs accept `int64_t` time inputs, so callers rely on monotonic/non-negative semantics.

Study notes:
- This header makes clear that event timestamps are stored as a scalar clock value, not as wall-clock time.

## `sources/babeltrace/src/ctf-writer/event-class.c`
Purpose: implements event-class creation, teardown, freeze/validation helpers, payload/context field-type accessors, field addition, and metadata serialization.

Important symbols/configuration:
- `bt_ctf_event_class_common_initialize()` creates default payload type as a structure, sets `id = -1`, allocates `name` and empty `emf_uri`.
- `bt_ctf_event_class_common_freeze()` freezes the class and its context/payload field types.
- `bt_ctf_event_class_common_validate_single_clock_class()` ensures all recursively mapped clock classes match an expected one.
- Public API wraps common helpers for ID, log level, EMF URI, stream class, payload/context types, and payload field enumeration.
- `bt_ctf_event_class_serialize()` emits CTF `event { ... }` metadata, including `stream_id`, optional `loglevel`, `model.emf.uri`, context, and payload fields.

Dependencies/integration:
- Tied to field-type validation/serialization, stream-class ownership, metadata context, and trace/writer utilities.
- Event instances in [`event.c`](#sourcesbabeltracesrcctf-writereventc) depend on the event class being frozen/validated and attached to a stream class.

Risks:
- `bt_ctf_event_class_set_payload_field_type()` ultimately uses the common inline setter which does not check `frozen`, unlike context-field setter; payload replacement after freeze looks possible from visible code.
- `bt_ctf_event_class_add_field()` validates field name but not explicit recursion/cycle hazards beyond lower-level structure logic.
- `attr_value` in serializer is unused noise, suggesting leftover code and possible maintenance drift.

Study notes:
- The “common” event-class layer exists to share logic across writer/internal variants.
- Default payload is always a structure, which is why many APIs assume structural payload semantics.

## `sources/babeltrace/src/ctf-writer/event-class.h`
Purpose: defines `bt_ctf_event_class_common` and a large set of inline common getters/setters used by the writer.

Important symbols/configuration:
- Fields: `context_field_type`, `payload_field_type`, `frozen`, `valid`, `name`, `id`, `log_level`, `emf_uri`.
- `valid` comment is important: valid implies frozen, but frozen does not imply valid.
- Inline setters enforce ID/log-level/EMF/context/payload invariants, manage refs, and emit logs.
- `bt_ctf_event_class_common_borrow_stream_class()` derives ownership via parent object.

Dependencies/integration:
- Integrates with field-type subsystem, stream class parentage, and logging/assert infrastructure.
- Used by both event-class implementation and event creation/validation flow.

Risks:
- `bt_ctf_event_class_common_set_payload_field_type()` lacks the `frozen` check present in `set_context_field_type()`, an obvious API asymmetry.
- `bt_ctf_event_class_common_borrow_payload_field_type()` does not log/guard null the way context borrow does; callers must handle absent payload carefully.

Study notes:
- The header contains much of the actual policy, not just declarations.
- Parent-based ownership of stream class is central to how event classes are attached into the trace model.

## `sources/babeltrace/src/ctf-writer/event.c`
Purpose: implements event creation, validation against trace/stream/event-class field types, field instantiation, freezing, setters/getters for event fields, and payload/context serialization.

Important symbols/configuration:
- `bt_ctf_event_common_validate_types_for_create()` gathers packet/stream/event field types and calls `bt_ctf_validate_class_types()`.
- `bt_ctf_event_common_create_fields()` materializes header, stream-event-context, context, and payload fields from validated field types.
- `bt_ctf_event_common_initialize()` is the core constructor: checks stream-class attachment, validates single clock-class usage, validates types, optionally auto-maps clock classes, creates fields, replaces validated type copies back into owning objects, freezes stream class, sets `stream_class->clock_class`, and marks stream/event class valid.
- `bt_ctf_event_set_*()` functions enforce “hot” mutability and exact field-type equality with registered types.
- `bt_ctf_event_serialize()` serializes event context and payload fields.

Dependencies/integration:
- Deeply coupled to `stream-class`, `trace`, `validation`, `field-types`, `fields`, and `clock-class`.
- This is the point where abstract field-type schemas become concrete event field instances.

Risks:
- Initialization has complex ownership transfer and cleanup paths; regressions here will likely be refcount bugs or leaked temporary validated types.
- `bt_ctf_event_set_header()` unconditionally dereferences `event->common.header_field->field`; if an event has no header wrapper, this path is unsafe.
- Validation and auto-mapping depend on external helpers not shown here; this file assumes they correctly canonicalize type trees and clock mappings.

Study notes:
- Event creation is also a schema finalization step: it freezes the stream class and marks classes valid.
- The event keeps a direct class reference until parented into a stream, then relies on shared ancestry for lifetime.

## `sources/babeltrace/src/ctf-writer/event.h`
Purpose: declares the shared event/event-class concrete structs plus common initialization/finalization and borrow helpers.

Important symbols/configuration:
- `struct bt_ctf_event_common` holds class pointer, wrapped header field, stream-event-context field, context field, payload field, and `frozen`.
- `bt_ctf_event_common_validate` / `bt_ctf_event_common_set_is_frozen` compile to real checks only under `BT_DEV_MODE`; otherwise they become cheap no-ops/macros.
- `BT_CTF_ASSERT_PRE_EVENT_COMMON_HOT` is the precondition used by mutable event setters.
- `bt_ctf_event_common_finalize()` releases all field refs and conditionally drops the class ref when the event has no parent.

Dependencies/integration:
- Sits between generic object/refcount infrastructure and concrete writer event/event-class implementations.
- Pulls in serialization (`ctfser`), validation, field wrappers, and stream/event public types.

Risks:
- Dev-mode-only validation means some invariants are debug-only and not enforced in production builds.
- Self-include of `"event.h"` is harmless because of include guards, but it is noisy and suggests header hygiene issues.

Study notes:
- Header wrapper indirection for event headers is special-case lifecycle handling, unlike plain context/payload fields.
- The finalizer comment is useful for understanding when class references are owned explicitly versus via parent hierarchy.

## `sources/babeltrace/src/ctf-writer/field-path.c`
Purpose: implements a small refcounted path object describing how a field type refers to another field (used for sequence lengths and variant tags).

Important symbols/configuration:
- `bt_ctf_field_path_create()` initializes `root = BT_CTF_SCOPE_UNKNOWN` and an `indexes` `GArray<int>`.
- `bt_ctf_field_path_clear()`, `bt_ctf_field_path_copy()`, `get_root_scope()`, `get_index_count()`, `get_index()` provide basic path operations.
- `-1` index semantics are documented in the header, not here.

Dependencies/integration:
- Used by sequence and variant field types in [`field-types.c`](#sourcesbabeltracesrcctf-writerfield-typesc).
- Depends on GLib arrays and shared object lifetime.

Risks:
- `bt_ctf_field_path_clear()` assumes `field_path` and `indexes` are valid; there is no null guard.
- API is intentionally low-level; callers must maintain root scope and index semantics correctly.

Study notes:
- This object encodes structural navigation only, not actual field lookup execution.
- Copy is shallow in terms of primitive index values, which is exactly what this type needs.

## `sources/babeltrace/src/ctf-writer/field-path.h`
Purpose: declares the field-path representation and accessors.

Important symbols/configuration:
- `struct bt_ctf_field_path` has `root` scope and `indexes` (`GArray<int>`).
- Comment explains index semantics, including `-1` meaning “current array/sequence element”.

Dependencies/integration:
- Imported by field-type code to attach resolved tag/length references.
- Depends on common/public field-type scope enums and object base.

Risks:
- Publicly visible internal layout again allows mutation outside helper functions.
- Signed `int` indexes are semantically overloaded (`-1` sentinel plus non-negative positions).

Study notes:
- The combination of root scope + path indexes is enough to resolve relative references in CTF compound types.

## `sources/babeltrace/src/ctf-writer/field-types.c`
Purpose: this is the core CTF writer field-type subsystem. It defines initialization, validation, mutation, serialization, comparison, copying, freeze behavior, clock-class mapping, and constructors for integer, enum, float, string, struct, variant, array, and sequence types.

Important symbols/configuration:
- Per-type init/destroy/freeze/validate/set-byte-order/copy/compare methods are stored in `bt_ctf_field_type_common_methods`.
- Validation is recursive and type-specific:
  - integer: cannot be signed if mapped to a clock class.
  - enum: container must validate and mapping list must be non-empty.
  - sequence: must have a length field name and valid element type.
  - variant: must have tag name/type, non-overlapping enum tag ranges, and valid child field types.
- Freeze caches alignments and recursively freezes children.
- Serialization emits CTF metadata syntax via `spec.writer.serialize_func`.
- Comparison is recursive across full structure and metadata-affecting attributes.
- Copy routines deep-copy nested types and field-path attachments.
- `bt_ctf_field_type_common_validate_single_clock_class()` enforces that a type tree resolves to at most one mapped clock class.

Dependencies/integration:
- Central dependency hub for clocks, field paths, fields, metadata context, object lifetime, byte-order helpers, identifier validation, and higher-level event/stream validation.
- Event creation and metadata emission rely heavily on these routines behaving consistently before and after freezing.

Risks:
- Visible correctness issues:
  - `bt_ctf_field_type_common_integer_compare()` logs differing mapped clock classes but does not `goto end`, so unequal mapped clocks can compare equal.
  - `bt_ctf_field_type_common_validate_single_clock_class()` calls `bt_ctf_object_put_ref(mapped_clock_class)` on a borrowed pointer in the mismatch path; that refcount action looks wrong.
  - `bt_ctf_field_type_variant_copy_recursive()` copies `GArray *ranges` with `copy_entry->ranges[range_i] = entry->ranges[range_i];`, which treats `GArray *` like a flat array and looks invalid.
- Some setters do not check `frozen` (`array_set_element_field_type`, `sequence_set_element_field_type`, `variant_set_tag_field_type`, path setters), unlike most mutation APIs.
- Variant field resolution via `check_ranges_overlap*()` uses an “overlaps” query mechanism that conflates exact mapping-name match with range overlap; this deserves careful rereading when debugging selection behavior.
- Serialization assumes identifiers/labels may need escaping by prefixing `_`, but only some string content is escaped; metadata-safety edge cases likely exist.

Study notes:
- The object model is split between generic `bt_ctf_field_type_common_*` functions and thin exported wrappers.
- `GQuark` is used heavily for field/mapping names to speed lookup and equality.
- Freezing is both an immutability step and a validation/cache barrier.
- Clock-class mapping is only legal on unsigned integers and becomes a cross-cutting invariant checked at event/stream validation time.
