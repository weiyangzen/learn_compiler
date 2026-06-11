## `sources/babeltrace/include/babeltrace2/trace-ir/field.h`
- Purpose: Public trace IR field API. Defines the runtime container model for event/packet data and the accessor/mutator surface for all field kinds.
- Important symbols/configuration: Opaque `bt_field`; type/class queries `bt_field_get_class_type()`, `bt_field_borrow_class*()`; per-kind setters/getters for bool, bit array, signed/unsigned integer, enumeration label lookup, real, string, BLOB, array, structure, option, and variant fields; multiple status enums mirror generic `__BT_FUNC_STATUS_*`; MIP-gated APIs are marked with `@bt_since{1}` and `@bt_pre_field_with_mip{..., 1}`.
- Dependencies: Includes `<stdint.h>` and `babeltrace2/types.h`; many APIs explicitly depend on field-class APIs and event/packet borrow APIs referenced in docs.
- Integration role: This is the value-manipulation layer for instantiated trace data. Stream/packet/event objects expose root fields; callers walk/modify nested data through this header.
- Risks: Many APIs are stateful and order-sensitive: dynamic arrays/BLOBs need length set first; options/variants need selection state first; string append requires prior initialization/clear; returned pointers are borrowed and often invalidated on modification; many setters require “hot” (mutable, unfrozen) objects; integer writes must respect field-class ranges.
- Study notes: The file documents the conceptual inheritance hierarchy even though all concrete objects use the same `bt_field` C type. Pay attention to which behavior is delegated to the field class (`*_get_mapping_labels`, active flag labels) versus stored in the field instance.

## `sources/babeltrace/include/babeltrace2/trace-ir/packet.h`
- Purpose: Public API for trace packets, a conceptual grouping of events within a stream.
- Important symbols/configuration: Opaque `bt_packet`; creation via `bt_packet_create()` only when the parent stream class supports packets; accessors `bt_packet_borrow_stream*()` and `bt_packet_borrow_context_field*()`; refcount API plus convenience macros `BT_PACKET_PUT_REF_AND_RESET` and `BT_PACKET_MOVE_REF`.
- Dependencies: Includes `babeltrace2/types.h`; packet creation/access is coupled to stream and field abstractions.
- Integration role: Packets sit between streams and events in trace formats that support them. Their context field provides per-packet shared data, and packet existence affects which message constructors callers must use.
- Risks: `bt_packet_create()` has a strict precondition on stream-class packet support. Context field may be `NULL`. Borrowed references follow lifetime of the owning packet only.
- Study notes: This header is thin by design; most packet shape is configured upstream in `stream-class.h` through packet support and packet context field class.

## `sources/babeltrace/include/babeltrace2/trace-ir/stream-class.h`
- Purpose: Public metadata API for stream classes, defining what stream instances contain and which message/packet/discarded-data features they support.
- Important symbols/configuration: Creation `bt_stream_class_create*()`; containment queries for event classes; identity and metadata setters/getters (`id`, namespace, name, UID, user attributes); structural configuration for default clock class, packet context field class, event common context field class; feature toggles for automatic IDs, packets, discarded events, discarded packets, and associated default clock snapshots; refcount macros.
- Dependencies: Includes `babeltrace2/types.h`; directly references trace class, event class, field class, clock class, and value APIs.
- Integration role: Central configuration point that determines downstream object creation rules for streams, packets, events, and message forms. It bridges trace-class metadata to stream/runtime behavior.
- Risks: Many setters require “hot” objects and some freeze passed field classes on success. Packet/discarded support toggles have coupled preconditions with default clocks and packet support. MIP 1-only namespace/UID accessors are explicitly gated. Reusing a field class already attached elsewhere is forbidden.
- Study notes: This header is the policy layer of the trace IR. The most important mental model is that stream-class flags constrain not just metadata but which runtime creation APIs are legal later.

## `sources/babeltrace/include/babeltrace2/trace-ir/stream.h`
- Purpose: Public API for stream instances, modeled as conceptual message timelines within a trace.
- Important symbols/configuration: Creation `bt_stream_create*()` based on whether the class auto-assigns IDs; class/trace borrow accessors; property accessors for numeric ID, optional name, and user attributes; refcount API and move/reset macros.
- Dependencies: Includes `babeltrace2/types.h`; bound to `bt_stream_class`, `bt_trace`, and `bt_value`.
- Integration role: Runtime instance of a stream class. Messages, packets, and clock snapshots conceptually belong to a stream even though the stream object itself does not store messages.
- Risks: Creation preconditions depend on the stream class’s automatic-ID mode and on trace uniqueness for a given class/ID pair. Returned user attributes are borrowed mutable map values; mutation after freezing is disallowed by “hot” preconditions.
- Study notes: The docs emphasize that clocks are represented on messages as snapshots, not as mutable clock objects reachable from streams. That distinction matters for understanding why stream APIs are mostly metadata/lifetime oriented.

## `sources/babeltrace/include/babeltrace2/trace-ir/trace-class.h`
- Purpose: Public metadata API for trace classes, the root class for trace instances and the container of stream classes.
- Important symbols/configuration: Creation from `bt_self_component` via `bt_trace_class_create()`; stream-class enumeration/lookup; toggles for automatic stream-class IDs; user-attributes access; MIP version query `bt_trace_class_get_graph_mip_version()`; destruction listener registration/removal with listener IDs; refcount macros.
- Dependencies: Includes `babeltrace2/types.h`; depends on self-component, stream-class, value, and listener ID types.
- Integration role: Top-level schema object that scopes stream-class IDs and exposes graph/MIP context to downstream APIs.
- Risks: Frozen trace classes still allow some mutations (adding stream classes, adding listeners), so callers must distinguish “fully immutable” from Babeltrace’s narrower freeze semantics. Listener APIs require careful ID tracking. MIP-sensitive behavior is surfaced here but enforced elsewhere too.
- Study notes: This file is important for lifecycle and ownership boundaries: trace classes originate from components, can outlive some configuration phases, and control whether stream classes get explicit or automatic IDs.

## `sources/babeltrace/include/babeltrace2/trace-ir/trace.h`
- Purpose: Public API for trace instances, the runtime container of streams plus trace-scoped properties.
- Important symbols/configuration: Creation `bt_trace_create()` from a trace class; class and stream borrow APIs; optional namespace/name/UUID-or-UID/environment/user-attributes properties; environment entry insertion and lookup functions; destruction listener APIs; refcount macros.
- Dependencies: Includes `babeltrace2/types.h`; tied to trace class, stream, value, UUID, and listener ID abstractions.
- Integration role: Runtime root object that aggregates streams and carries trace-level metadata exported to components and message consumers.
- Risks: UUID APIs are MIP 0 only while UID/namespace are MIP 1 only; callers must branch on effective MIP. Environment values are restricted to signed integers or strings. Borrowed environment/value pointers become invalid on trace modification. Some declarations lack visible `__BT_NOEXCEPT` decoration (`bt_trace_set_uid`, `bt_trace_get_uid`), which is ABI-notable if intentional.
- Study notes: The file shows Babeltrace’s migration from UUID-based identity in MIP 0 to name+UID in MIP 1. Environment storage is intentionally narrow, unlike the more general `bt_value` user-attributes map.

## `sources/babeltrace/include/babeltrace2/types.h`
- Purpose: Central forward-declaration and common-type header shared by the public API.
- Important symbols/configuration: Opaque typedefs for nearly all public object types; `bt_bool` with `BT_TRUE`/`BT_FALSE`; `bt_listener_id`; `bt_uuid` as `const uint8_t *`; `bt_property_availability`; `bt_message_array_const`.
- Dependencies: Includes `<stdint.h>` only; guarded to require inclusion through `babeltrace.h`.
- Integration role: Minimizes header coupling and stabilizes ABI by exposing opaque pointers instead of struct layouts.
- Risks: `bt_bool` is an `int`, not C99 `bool`, explicitly for ABI reasons. `bt_uuid` is pointer-based, so ownership/lifetime come from the producing object, not the type itself. There is a duplicated `typedef struct bt_message_iterator bt_message_iterator;`, harmless in C but a sign to watch generator/manual header hygiene.
- Study notes: This file explains the ABI strategy of the library better than most others: forward declarations plus simple scalar typedefs keep the surface C-compatible and binary-stable.

## `sources/babeltrace/include/babeltrace2/util.h`
- Purpose: Small utility API, currently exposing clock-cycle to nanoseconds conversion.
- Important symbols/configuration: Status enum `bt_util_clock_cycles_to_ns_from_origin_status`; function `bt_util_clock_cycles_to_ns_from_origin(cycles, frequency, offset_seconds, offset_cycles, ns_from_origin)`.
- Dependencies: Includes `<stdint.h>`; relies on generic function-status constants defined elsewhere.
- Integration role: Standalone helper for code that needs timestamp normalization without going through a clock-class object.
- Risks: Preconditions are strict: nonzero/non-`UINT64_C(-1)` frequency, `offset_cycles < frequency`, output pointer non-null. Overflow is surfaced explicitly and must be handled; negative final timestamps are valid.
- Study notes: The documentation spells out the exact arithmetic sequence. This is useful for auditing conversions elsewhere because it defines the canonical semantics for cycle/offset handling.

## `sources/babeltrace/include/babeltrace2/value.h`
- Purpose: Generic JSON-like value system used independently and as the metadata/user-attributes substrate across the API.
- Important symbols/configuration: Opaque `bt_value`; type enum `bt_value_type` with inheritance encoded as bit flags; inline type predicates; singleton `bt_value_null`; creation/set/get APIs for scalar types; array/map mutation and traversal APIs; deep copy and equality; refcount macros.
- Dependencies: Includes `<stdint.h>`, `<stddef.h>`, and `babeltrace2/types.h`.
- Integration role: Shared structured-data format for component parameters, query parameters, trace IR user attributes, and map/array-style metadata.
- Risks: Null value is not `NULL`; callers must distinguish “missing entry” (`NULL`) from “entry exists with null value” (`bt_value_null`). Array/map mutation forbids recursive self-containment. Many borrow APIs return pointers valid only until the container is modified. Iteration callbacks must not mutate the iterated map. Type inheritance uses bitmasks, so equality checks and `bt_value_type_is()` serve different purposes.
- Study notes: This header defines one of the most reusable sub-APIs in the repository. The bitmask-based type hierarchy is subtle but important: “integer” is abstract and only meaningful through `bt_value_type_is()`.

## `sources/babeltrace/include/babeltrace2/version.h`
- Purpose: Read-only library version/introspection API.
- Important symbols/configuration: Getters for major/minor/patch plus optional development stage, VCS revision description, release name/description, extra name/description, and extra patch names.
- Dependencies: No local includes beyond the top-level include guard discipline.
- Integration role: Allows runtime identification of the linked `libbabeltrace2` build, including custom-build metadata.
- Risks: Many getters may return `NULL`, especially for development or non-custom builds; callers must not assume strings are present. The API exposes build metadata that may differ across packaging environments.
- Study notes: This is purely observational API surface, but the optional “extra patch names” string is useful for downstream distributors carrying local patches.

## `sources/babeltrace/m4/ac_extensions.m4`
- Purpose: Autoconf macro backport/override for enabling platform-specific feature-test macros consistently across older Autoconf versions.
- Important symbols/configuration: `AC_USE_SYSTEM_EXTENSIONS` and `gl_USE_SYSTEM_EXTENSIONS`; `AH_VERBATIM([USE_SYSTEM_EXTENSIONS], ...)` emits feature macros like `_GNU_SOURCE`, `_DARWIN_C_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_XOPEN_SOURCE`, `__EXTENSIONS__`; compile-time cache checks decide whether `__EXTENSIONS__` and `_XOPEN_SOURCE=500` are safe/needed.
- Dependencies: Autoconf/M4 primitives (`AC_DEFUN_ONCE`, `AC_BEFORE`, `AC_CHECK_HEADER`, `AC_COMPILE_IFELSE`, `AC_DEFINE`, `AC_REQUIRE`).
- Integration role: Build-system compatibility shim. It centralizes libc/platform extension enablement before compile tests and generated config headers are produced.
- Risks: Feature-test macros change visible libc/API surfaces and can affect portability subtly. The comments note ordering hazards with `AC_COMPILE_IFELSE`/`AC_RUN_IFELSE`; misuse in `configure.ac` or gnulib dependency declarations can cause warnings or wrong probe environments.
- Study notes: This is copied/adapted infrastructure, not project-specific logic. The most relevant part is the strict “must be AC_REQUIRE’d early” rule.

## `sources/babeltrace/m4/ae_check_sphinx.m4`
- Purpose: Autoconf macro that verifies the Python interpreter selected by `PYTHON` can import the `sphinx` package.
- Important symbols/configuration: Macro `AE_CHECK_PYTHON_SPHINX(PYTHON)`; inline Python snippet imports `sphinx` and prints `yes`/`no`; shell variable result stored in `PYTHON_SPHINX_EXISTS`.
- Dependencies: Autoconf `AC_DEFUN`; external dependency on a Python interpreter and the importable `sphinx` module.
- Integration role: Documentation-build probe that avoids trusting the `sphinx-build` executable’s shebang/interpreter choice.
- Risks: The result depends on the exact interpreter variable passed in, not the system default. It is a binary presence check only; it does not validate Sphinx version or extensions needed by the docs.
- Study notes: The file explains a concrete packaging issue: `sphinx-build` may use `/usr/bin/python`, so Babeltrace probes the module through the configured interpreter instead.
