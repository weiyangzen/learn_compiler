## `sources/babeltrace/src/lib/trace-ir/stream.c`
Implements `bt_stream` lifecycle and public accessors/mutators: `bt_stream_create[_with_id]()`, `bt_stream_set_name()`, user-attribute setters, and ref helpers. Creation depends on `bt_trace_add_stream()` and `bt_trace_get_automatic_stream_id()`, enforces same trace class and per-stream-class ID uniqueness, initializes a packet object pool with `bt_packet_new`/`bt_packet_destroy`, and freezes the stream class after attachment. Risks/notes: trace freezing happens as a side effect of adding a stream; uniqueness is only within a given stream class; `bt_stream_get_id()` uses `BT_ASSERT_PRE_DEV_SC_NON_NULL(stream)` which looks like a likely assertion-macro typo.

## `sources/babeltrace/src/lib/trace-ir/stream.h`
Defines the in-memory `struct bt_stream`: shared base object, owned `user_attributes`, owned `class`, optional `name`, numeric `id`, packet pool, and `frozen` bit. `bt_stream_freeze` is a dev-mode-only macro wrapper around `_bt_stream_freeze()`, and `bt_stream_borrow_trace_inline()` derives the owning trace through the parent object link. Study note: trace ownership is encoded through the generic object parent mechanism, not a dedicated field.

## `sources/babeltrace/src/lib/trace-ir/trace-class.c`
Implements `bt_trace_class` creation, destruction listeners, stream-class lookup, automatic stream-class-ID policy, user attributes, and ref helpers. It pulls the graph MIP version from the owning component graph, allocates `GPtrArray` storage for stream classes, and uses destruction listeners with refcount guards plus temporary error preservation/restoration. Risks/notes: listener “slot reuse” uses `g_array_insert_val()` after finding a null slot, which shifts later entries and can invalidate existing listener IDs; freeze only flips a flag, so mutability rules are enforced by callers/assertions elsewhere.

## `sources/babeltrace/src/lib/trace-ir/trace-class.h`
Defines `struct bt_trace_class`: shared base, effective `mip_version`, owned `user_attributes`, `stream_classes`, automatic-ID policy flag, destruction listener array, and `frozen` state. Like stream/trace headers, `bt_trace_class_freeze` is a no-op outside `BT_DEV_MODE`. ABI note: this header fixes the internal layout used across the trace IR implementation, including listener storage and the stream-class registry container type.

## `sources/babeltrace/src/lib/trace-ir/trace.c`
Implements `bt_trace` lifecycle plus namespace/name/UUID-or-UID/environment/stream/destruction-listener APIs. `bt_trace_create()` wires owned containers (`streams`, `environment`, per-stream-class stream-count hash table, listener array), keeps a ref to the trace class, and `bt_trace_add_stream()` both parents the stream and freezes the trace while updating the per-stream-class auto-ID counter. Risks/notes: environment entries become individually frozen after insertion; `bt_trace` destruction listener slot reuse has the same `g_array_insert_val()` ID-shift risk as trace classes; MIP version gates UUID vs UID behavior and namespace availability.

## `sources/babeltrace/src/lib/trace-ir/trace.h`
Defines `struct bt_trace`: shared base, owned `user_attributes`, owned trace class, optional namespace/name, a MIP-dependent `uid_or_uuid` union, environment value object, stream array, per-stream-class stream-count hash table, listeners, and `frozen`. Exposes internal helpers `bt_trace_add_stream()` and `bt_trace_get_automatic_stream_id()` plus the dev-mode freeze macro. Study note: automatic stream IDs are tracked per stream class within one trace, not globally.

## `sources/babeltrace/src/lib/trace-ir/utils.c`
This translation unit is effectively a stub: it only sets `BT_LOG_TAG`, includes logging, and includes `<glib.h>`. Integration role is mainly to provide a compilation unit for the trace-IR utils area even though all visible helpers live inline in the header. Study note: any meaningful logic for this module is header-only in the provided subset.

## `sources/babeltrace/src/lib/trace-ir/utils.h`
Provides inline numeric/time utility helpers used by trace/clock code: cycle-to-nanosecond conversion, base-offset computation, ns-from-origin computation, and signed/unsigned bit-width range tests. It depends on `clock-class.h` for `bt_clock_class` fields and is careful about overflow detection, especially around second-to-nanosecond conversion and large cycle values. Risks/notes: conversions use `double` for non-1 GHz frequencies, so precision can be lossy for large values; `bt_util_ns_from_origin_inline()` explicitly documents an unresolved overflow FIXME.

## `sources/babeltrace/src/lib/util.c`
Exports the public `bt_util_clock_cycles_to_ns_from_origin()` wrapper around the inline trace-IR utility functions. It validates frequency and `offset_cycles < frequency`, computes the base offset with overflow detection, then converts cycles to ns-from-origin and maps failures to `BT_FUNC_STATUS_OVERFLOW_ERROR`. Integration note: this is the API-facing bridge from `babeltrace2/babeltrace.h` into the internal inline helpers.

## `sources/babeltrace/src/lib/value.c`
Central dynamic value-object implementation: singleton null, bool/integer/real/string/array/map creation, deep copy, deep equality, recursive freeze, array/map mutation, map extension, traversal, and ref helpers. It depends heavily on GLib containers (`GString`, `GPtrArray`, `GHashTable`) and the common refcount/assert/error infrastructure; arrays/maps own contained values via registered destroy callbacks, and freezing propagates recursively into nested containers. Risks/notes: `bt_value_bool_set()` lacks the hot/frozen precondition present on other mutators; `bt_value_integer` access relies on a confusing signed/unsigned union field naming defined in the header; map extension is replace-by-deep-copy, not structural merge.

## `sources/babeltrace/src/lib/value.h`
Defines the internal `bt_value` hierarchy and layouts for all concrete value types. Important ABI/configuration details are the `type` tag, `frozen` bit, container representations (`GPtrArray`, `GHashTable`), and the dev-mode-only `bt_value_freeze` macro. Risk/study note: `struct bt_value_integer` names its union fields as `i`/`u` with types that appear swapped semantically, which is layout-safe but easy to misuse.

## `sources/babeltrace/src/logging/comp-logging.h`
Adds component-aware logging macros on top of the generic logging layer, prepending component or component-class names and offering “append cause” variants that also feed the thread-local error stack. It depends on public component APIs (`bt_component_get_name()`, `bt_component_class_get_name()`, self-component conversions) plus the lower-level `logging/log.h` macros. Risk: `BT_COMP_CLASS_LOG_ERRNO` appears malformed, with a missing comma before `##__VA_ARGS__`, so that macro is a likely compile-time or call-site formatting bug.

## `sources/babeltrace/src/logging/log-api.c`
Implements the low-level logging backend: TLS message buffer, date/time caching per millisecond, PID/TID formatting across platforms, colorized prefixes, `printf`/`errno`/memory-dump writers, and a final single `write()` to `stderr`. Dependencies are libc/OS APIs, GLib’s `g_strerror()`, portability shims, and the inline helpers/macros from `log-api.h`. Risks/notes: output can truncate silently because formatting writes into a fixed 16 KiB TLS buffer; thread safety relies on TLS rather than locks.

## `sources/babeltrace/src/logging/log-api.h`
Defines log levels, runtime/build-time enablement macros, public write functions, environment-driven log-level initialization, and the macro front-end that captures file/function/line. `BT_LOG_MINIMAL_LEVEL` is mandatory at build time, while `BT_LOG_ON_CUR_LVL()` handles runtime filtering. Integration note: this header is the core contract underneath both `log.h` and component-specific logging wrappers.

## `sources/babeltrace/src/logging/log.h`
Builds the convenience logging macro family (`BT_LOGT/D/I/W/E/F...`) on top of `log-api.h`, using per-translation-unit `BT_LOG_OUTPUT_LEVEL` and optional `BT_LOG_TAG`. It completely compiles out disabled levels through `BT_LOG_ENABLED_*` branches and falls back to `_BT_LOG_UNUSED()` so call-site arguments still type-check. Study note: runtime cost is intentionally kept low, but `BT_LOG_OUTPUT_LEVEL` should remain a simple expression because it is evaluated at every enabled call site.

## `sources/babeltrace/src/param-parse/param-parse.c`
Implements a GLib `GScanner`-based parser for a top-level INI-like `key=value,key2=value2` parameter string with nested arrays (`[...]`) and maps (`{...}`). Values can be signed integers, explicit unsigned integers with `+`, floats, double-quoted strings, booleans/null via identifiers, or nested containers; results are built as `bt_value` maps/arrays. Risks/notes: duplicate map keys are silently overwritten through `bt_value_map_insert_entry()` semantics; the parser only accepts double-quoted strings and unquoted map keys matching the configured identifier grammar.

## `sources/babeltrace/src/param-parse/param-parse.h`
Declares `bt_param_parse(const char *arg, GString *ini_error)`, returning an owned `bt_value *` map or `NULL` on error. The header is intentionally thin and ties the parser to the public value API plus GLib string error reporting. Study note: callers are responsible for owning both the returned value object and the mutable `GString` used as an output buffer.

## `sources/babeltrace/src/plugins/common/muxing/muxing.cpp`
Implements `muxing::MessageComparator`, which orders Babeltrace messages for multiplexing by trace identity/UUID, trace name, stream-class ID, stream ID, message type priority, and type-specific payload details such as event class, discarded-message counts, and clock snapshots/classes. It depends on the C++ bt2 wrappers, UUID helpers, and message/stream/trace metadata accessors, with MIP-version-sensitive comparisons for trace and clock identity. Risks/notes: in discarded-packets comparison, `_compareOptionals(leftDiscPkts.count(), leftDiscPkts.count(), ...)` compares the left count to itself instead of the right count, so count mismatches are missed; ordering treats present optional values as “smaller” than absent ones.

## `sources/babeltrace/src/plugins/common/muxing/muxing.hpp`
Declares the `MessageComparator` interface and helper comparison methods, storing only `_mGraphMipVersion` as state. The design keeps most comparison helpers `static`, with MIP-dependent logic isolated in the non-static clock/stream/message comparison methods. Risk/study note: `_compareMessages()` is declared but not defined in the visible implementation and appears unused.

## `sources/babeltrace/src/plugins/common/param-validation/param-validation.c`
Implements recursive parameter validation against descriptor trees: type checking, map-key allowlists/required entries, array length bounds plus element validation, string choice validation, custom validation callbacks, and scoped error-path construction. It uses a scope stack (`foo.bar[2]`) to produce targeted error messages and builds on `bt_value_map_foreach_entry_const()` for map traversal. Integration/risk notes: unknown keys are hard errors, missing mandatory keys are detected after traversal, and callers must free the returned `gchar *error`.

## `sources/babeltrace/src/plugins/common/param-validation/param-validation.h`
Defines the descriptor schema for validation: map entry lists, array bounds, string choices, custom validators, status codes, and small C++ convenience constructors. `BT_PARAM_VALIDATION_MAP_VALUE_ENTRY_END` terminates descriptor arrays, and `BT_PARAM_VALIDATION_INFINITE` expresses no max array length. Study note: custom validators override all other descriptor fields and must call `bt_param_validation_error()` themselves to populate context-rich messages.

## `sources/babeltrace/src/plugins/ctf/common/lttng-index.hpp`
Defines packed on-disk structs for LTTng CTF packet index files: `ctf_packet_index_file_hdr` and `ctf_packet_index`, plus format constants and the legacy `CTF_INDEX_1_0_SIZE` boundary. Comments state all integer fields are big-endian, so consumers must endian-swap elsewhere; `__packed__` makes layout ABI-sensitive. Integration note: this header is binary-tooling critical because it codifies the exact index-file wire format, including the 1.0/1.1 field boundary at `stream_instance_id`.
