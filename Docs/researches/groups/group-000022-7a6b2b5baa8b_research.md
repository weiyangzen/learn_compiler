## `sources/babeltrace/src/ctf-writer/trace.c`
- Purpose: implements the CTF writer trace object lifecycle, trace/stream-class assembly, semantic validation gates, metadata serialization, and exported `bt_ctf_trace_*` wrappers over the common trace core.
- Important symbols: `bt_ctf_trace_common_initialize/finalize`, setters for name/UUID/environment/native byte order/packet header type, `bt_ctf_trace_common_add_stream_class()`, semantic validators `packet_header_field_type_is_valid()`, `packet_context_field_type_is_valid()`, `event_header_field_type_is_valid()`, and metadata builders `append_trace_metadata()`, `append_env_metadata()`, `bt_ctf_trace_get_metadata_string()`.
- Dependencies: GLib containers/strings, object refcount helpers, attribute/value APIs, field-type introspection/serialization, stream/stream-class/event-class APIs, clock-class APIs, validation/visitor helpers, and UUID/byte-order helpers.
- Integration role: this is the central coordinator between author-facing trace configuration and lower-level field-type validation; when a stream class is added it validates trace, stream class, and each event class, may assign stream IDs, may auto-map clock classes, replaces validated field types, and freezes objects on success.
- Risks: semantics are enforced late in `add_stream_class()`, so misconfigured field types can survive until freeze time; environment mutation rules differ once frozen; `next_stream_id` overflow is checked but only after increment/use; metadata generation requires byte order to be fully resolved and silently skips unsupported env value types.
- Study notes: follow the success path in `bt_ctf_trace_common_add_stream_class()` carefully; it is the core control-flow hub for ownership transfer, validation-output replacement, freezing, and final parent linkage.

## `sources/babeltrace/src/ctf-writer/trace.h`
- Purpose: declares `bt_ctf_trace_common`, the writer-facing `bt_ctf_trace`, and many inline accessors/helpers used throughout the CTF writer.
- Important symbols: `struct bt_ctf_trace_common` fields (`frozen`, `valid`, `environment`, `clock_classes`, `stream_classes`, `streams`, `packet_header_field_type`, `next_stream_id`), borrow/get helpers, `bt_ctf_trace_common_freeze()`, and public declarations for metadata creation and trace traversal.
- Dependencies: GLib, UUID support, attributes, values, validation, object model, stream/clock/field-type common APIs, and public writer headers.
- Integration role: serves as the state contract shared by trace implementation and other writer modules; inlines encode invariants like bounds checks and non-null preconditions.
- Risks: many helpers return borrowed pointers directly from internal arrays/hash-backed structures, so callers must respect object lifetime/refcount rules; `valid` implies frozen, but that invariant is comment-only here.
- Study notes: the header is worth reading alongside `trace.c`; the inlines clarify which operations are intended to be cheap lookups versus full exported APIs.

## `sources/babeltrace/src/ctf-writer/utils.c`
- Purpose: provides identifier validation against reserved CTF/TSDL keywords.
- Important symbols: reserved keyword table, lazy one-time initializer `try_init_reserved_keywords()`, destructor `trace_finalize()`, and exported `bt_ctf_identifier_is_valid()`.
- Dependencies: GLib hash/quark APIs, libc `strdup`/`strtok_r`, writer object/value headers only indirectly.
- Integration role: called by trace environment-field setters and likely other naming sites to reject reserved identifiers before metadata emission.
- Risks: validation is narrow: it rejects empty strings and tokens matching reserved words split on spaces, but visible code does not enforce a broader lexical grammar beyond keyword exclusion.
- Study notes: the tokenization-by-space behavior is easy to miss; this function is not a full parser, only a reserved-word screen plus null/empty checks.

## `sources/babeltrace/src/ctf-writer/utils.h`
- Purpose: houses common writer casting macros, small debug-string helpers for enums, a search-query struct, and a field-path pretty-printer.
- Important symbols: `BT_CTF_TO_COMMON`, `BT_CTF_FROM_COMMON`, `struct bt_ctf_search_query`, `bt_ctf_field_type_id_string()`, `bt_ctf_byte_order_string()`, `bt_ctf_string_encoding_string()`, `bt_ctf_integer_base_string()`, `bt_ctf_scope_string()`, `bt_ctf_event_class_log_level_string()`, `bt_ctf_field_path_string()`.
- Dependencies: public writer enums, GLib `GString`, field-path API.
- Integration role: mostly logging/diagnostics support used throughout the writer codebase to produce stable textual descriptions of enum values and paths.
- Risks: these helpers return string literals for known enum values and `"(unknown)"` otherwise; callers relying on exhaustive enum coverage need to tolerate fallback strings.
- Study notes: `BT_CTF_TO_COMMON`/`FROM_COMMON` are widely used bridge macros between public wrapper structs and shared “common” implementations.

## `sources/babeltrace/src/ctf-writer/validation.c`
- Purpose: resolves and validates trace/stream/event field types, creating frozen copies when recursive resolution could mutate sequence/variant-bearing types.
- Important symbols: `validate_trace_types()`, `validate_stream_class_types()`, `validate_event_class_types()`, `field_type_contains_sequence_or_variant_ft()`, `bt_ctf_validate_class_types()`, `bt_ctf_validation_replace_types()`, `bt_ctf_validation_output_put_types()`.
- Dependencies: resolve engine `bt_ctf_resolve_types()`, field-type validation/introspection, object refcount helpers, trace/stream/event common structs, values/environment.
- Integration role: this is the main field-type normalization layer used by trace assembly; it decouples “validate and maybe mutate copies” from “commit validated types back into owning classes”.
- Risks: ownership flow is subtle because original refs are acquired, maybe replaced with copies, then moved into output; error paths must release all partially created copies; duplicate `#include "field-types.h"` is harmless but noisy.
- Study notes: the copy-on-sequence/variant rule is the key design point; plain field-type trees can be validated in place, but resolvable types are copied and frozen before use.

## `sources/babeltrace/src/ctf-writer/validation.h`
- Purpose: defines validation flags, validation output container, and the public interface for class-type validation/replacement/cleanup.
- Important symbols: `bt_ctf_validation_flag_copy_field_type_func`, `enum bt_ctf_validation_flag`, `struct bt_ctf_validation_output`, `bt_ctf_validate_class_types()`, `bt_ctf_validation_replace_types()`, `bt_ctf_validation_output_put_types()`.
- Dependencies: forward declarations for trace/stream/event/field types and private values.
- Integration role: the API contract consumed primarily by `trace.c` to validate trace/stream/event field types in stages.
- Risks: the API depends on callers accurately passing existing validity flags; wrong flags can skip needed validation or copying.
- Study notes: read the comments closely; they define who owns field types before and after replacement, which is essential to understanding the `MOVE_REF` usage in the implementation.

## `sources/babeltrace/src/ctf-writer/values.c`
- Purpose: implements the writer’s internal value system: typed scalar/container values, singleton null, copy/compare/freeze logic, and mutable private-value builders.
- Important symbols: concrete structs for bool/int/real/string/array/map, singleton `bt_ctf_value_null`/`bt_ctf_private_value_null`, create/set/get APIs, `bt_ctf_value_copy()`, `bt_ctf_value_compare()`, `_bt_ctf_value_freeze()`, map extension `bt_ctf_value_map_extend()`.
- Dependencies: GLib `GString`, `GPtrArray`, `GHashTable`, common object lifetime helpers, assertion macros.
- Integration role: backs environment attributes and other structured configuration objects in the writer; private-value APIs allow mutation before freezing while public `bt_ctf_value` views expose read-only access.
- Risks: many mutators rely on precondition macros to enforce hot/non-frozen state; container insert/replace paths manage refs manually and are easy to misuse if mirrored elsewhere; map keys are stored as `GQuark`s, so equality is string-based but storage is interned.
- Study notes: the split between `struct bt_ctf_value` and `struct bt_ctf_private_value` is API-facing only; internally they are the same pointer type with mutability gated by API and freeze checks.

## `sources/babeltrace/src/ctf-writer/values.h`
- Purpose: declares the writer value API, status codes, value types, container operations, and private mutable constructors/mutators.
- Important symbols: `enum bt_ctf_value_status`, `enum bt_ctf_value_type`, `bt_ctf_value_freeze` macro, type predicates, copy/compare APIs, array/map accessors, private create/append/insert/set functions, `bt_ctf_value_type_string()`.
- Dependencies: public writer `types.h` and common macros.
- Integration role: defines the ABI-facing surface used by other writer modules for environment values and generic structured data.
- Risks: `bt_ctf_value_freeze` compiles to a no-op outside `BT_DEV_MODE`, so code must not rely on runtime freezing semantics in production builds unless enforced elsewhere.
- Study notes: distinguish “borrow” functions from ownership-returning functions; the naming is consistent and important for refcount correctness.

## `sources/babeltrace/src/ctf-writer/visitor.c`
- Purpose: supplies a generic helper to traverse hierarchical writer objects using a visitor callback and exposes simple accessors for visitor wrapper objects.
- Important symbols: `bt_ctf_visitor_helper()`, `bt_ctf_visitor_object_get_type()`, `bt_ctf_visitor_object_get_object()`.
- Dependencies: object put-ref macro and the visitor interface types declared in `visitor.h` / public headers.
- Integration role: `trace.c` uses the helper to walk stream classes from a trace; other object types can reuse the same pattern.
- Risks: `child_accessor()` is assumed to return a refcounted child that must be released after `child_visitor()`; if a child accessor returns a borrowed object this helper would over-release.
- Study notes: this file is small, but the lifetime convention inside `bt_ctf_visitor_helper()` is the key implicit contract.

## `sources/babeltrace/src/ctf-writer/visitor.h`
- Purpose: declares the generic visitor traversal callback types and the wrapper object passed to visitors.
- Important symbols: `bt_ctf_child_accessor`, `bt_ctf_child_count_accessor`, `bt_ctf_child_visitor`, `struct bt_ctf_visitor_object`, `bt_ctf_visitor_helper()`.
- Dependencies: public visitor enum/type definitions and common macros.
- Integration role: abstracts tree traversal from concrete trace/stream/event object implementations.
- Risks: callback signatures are weakly typed (`void *`), so misuse is only caught by convention/caller discipline.
- Study notes: pair this with `trace.c`’s `get_stream_class_count/get_stream_class/visit_stream_class` adapters to see intended use.

## `sources/babeltrace/src/ctf-writer/writer.c`
- Purpose: implements the top-level CTF writer object that owns a trace, initializes default packet-header metadata, manages the metadata file, and creates streams.
- Important symbols: `bt_ctf_writer_create/destroy`, `bt_ctf_writer_get_trace`, `bt_ctf_writer_create_stream`, environment/clock adders, metadata getters/flush, `bt_ctf_writer_set_byte_order`, `bt_ctf_writer_freeze`, `get_field_type()`, `bt_ctf_get_byte_order_string()`, and internal `init_trace_packet_header()`.
- Dependencies: trace/stream/stream-class/clock/field-type modules, UUID generation, endian helpers, filesystem syscalls, GLib strings, object model.
- Integration role: bridges in-memory trace configuration with on-disk metadata output; ensures a writer-created trace starts with standard `magic`, `uuid`, and `stream_id` packet-header fields.
- Risks: metadata file descriptor close check uses `> 0`, so fd `0` would be skipped; stream creation auto-adds the stream class to the trace if missing, which couples object construction to trace mutation; byte-order `NATIVE` is normalized here before trace metadata serialization.
- Study notes: `writer.c` is the main convenience layer over `trace.c`; read it to see defaults the raw trace API does not supply on its own.

## `sources/babeltrace/src/ctf-writer/writer.h`
- Purpose: declares the writer object, metadata serialization context, field-type alias enum, and helper APIs shared inside the writer implementation.
- Important symbols: `struct metadata_context`, `struct bt_ctf_writer`, `enum field_type_alias`, `get_field_type()`, `bt_ctf_get_byte_order_string()`, `bt_ctf_writer_freeze()`.
- Dependencies: GLib, dirent/sys types, public writer/trace headers, object core.
- Integration role: internal header binding trace metadata serialization and writer default field-type construction.
- Risks: the alias table exposed through `get_field_type()` is intentionally small and fixed; callers cannot request arbitrary aliases through this interface.
- Study notes: `metadata_context` is the state threaded through recursive field-type serialization from `trace.c` and stream-class serializers.

## `sources/babeltrace/src/ctfser/ctfser.c`
- Purpose: implements the low-level packet-oriented CTF stream serializer’s file lifecycle, packet opening/closing, and dynamic packet-size growth via aligned mmap/remap.
- Important symbols: `bt_ctfser_init/fini/open_packet/close_current_packet`, `_bt_ctfser_increase_cur_packet_size()`, and internal helpers `get_packet_size_increment_bytes()` and `mmap_align_ctfser()`.
- Dependencies: aligned mmap helpers, `bt_posix_fallocate`, page-size utility, GLib strings, POSIX file APIs, logging/assert infrastructure.
- Integration role: owns the backing stream file and maintains the mapped region into which the inline write helpers in `ctfser.h` emit bytes and bitfields.
- Risks: growth/unmap/remap is stateful and failure-prone; callers must respect packet open/close sequencing; final truncation depends on `stream_size_bytes` and can leave wrong file size if packet accounting is wrong upstream.
- Study notes: this file only manages the mapped file window; actual field writes live mostly in the header as inlines for speed.

## `sources/babeltrace/src/ctfser/ctfser.h`
- Purpose: defines the serializer state struct and a large set of inline, performance-sensitive packet-writing helpers for aligned/unaligned integers, floats, blobs, and strings.
- Important symbols: `struct bt_ctfser`, offset/size helpers, `_bt_ctfser_get_addr()`, `_bt_ctfser_has_space_left()`, `bt_ctfser_align_offset_in_current_packet()`, typed write helpers for signed/unsigned ints and floats, `bt_ctfser_write_data()`, `bt_ctfser_write_string()`.
- Dependencies: endian/bitfield helpers, aligned mmap wrapper, common alignment macros, GLib, POSIX types.
- Integration role: this is the binary emission layer for serialized CTF packets; higher-level stream/event code can write fields directly into mapped storage while the serializer manages growth and offset tracking.
- Risks: many helpers assume debug assertions hold; wrong size/alignment/byte-order inputs can abort; non-byte-aligned writes route through bitfield macros, making correctness dependent on external bitfield implementation.
- Study notes: the split between “byte-aligned no-align” and generic aligned writers explains the fast path for common integer encodings.

## `sources/babeltrace/src/fd-cache/fd-cache.cpp`
- Purpose: implements a small file-descriptor cache keyed by device/inode so repeated opens of the same file reuse an FD until the last handle is released.
- Important symbols: `struct file_key`, `struct fd_handle_internal`, `bt_fd_cache_init/fini`, `bt_fd_cache_get_handle()`, `bt_fd_cache_put_handle()`, plus hash/equality/destroy helpers.
- Dependencies: GLib hash table, POSIX `stat/open/close`, logging/assert support.
- Integration role: provides stable FD reuse across components that reopen files frequently; using `(dev, ino)` instead of path allows detection of replaced files at the same pathname.
- Risks: `bt_fd_cache_put_handle()` closes the FD manually and then removes the hash entry, whose destroy callback will also attempt to close unless the internal fd has been set to `-1`; visible code does not set it to `-1` before removal, so this is a likely double-close bug path.
- Study notes: the inode-based keying is the main design choice to notice; it is specifically meant to avoid stale reuse after file replacement.

## `sources/babeltrace/src/fd-cache/fd-cache.hpp`
- Purpose: declares the cache and handle structs plus the small public API.
- Important symbols: `struct bt_fd_cache_handle`, `struct bt_fd_cache`, `bt_fd_cache_handle_get_fd()`, `bt_fd_cache_init/fini/get_handle/put_handle`.
- Dependencies: GLib.
- Integration role: lightweight interface consumed by readers needing cached readonly FDs without exposing the internal refcount/key bookkeeping.
- Risks: the public handle is just a raw `fd` wrapper; users must return it with `bt_fd_cache_put_handle()` rather than treating it as a persistent FD owner.
- Study notes: the header intentionally hides internal lifetime fields, so the C++ file is required to understand refcount semantics.

## `sources/babeltrace/src/gen-version-i.sh`
- Purpose: build helper script that generates `common/version.i` from git state plus extra version metadata files.
- Important symbols/configuration: environment inputs `TOP_SRCDIR`, `ENABLE_GIT_VERSION`, optional `GREP`/`SED`; output macros `BT_VERSION_GIT`, `BT_VERSION_EXTRA_NAME`, `BT_VERSION_EXTRA_DESCRIPTION`, `BT_VERSION_EXTRA_PATCHES`.
- Dependencies: shell, `git`, `grep`, `sed`, `ls`, source-tree files under `version/` and `include/version.i`.
- Integration role: feeds version macros later exposed by library APIs in `lib/babeltrace2.c`; also keeps rebuild churn down by only replacing `common/version.i` when contents change.
- Risks: extra metadata sanitization is simple regex replacement; `ls`-based patch enumeration is order- and locale-sensitive unless the environment is controlled; git version generation is skipped outside a repo or when disabled.
- Study notes: release detection is explicit: clean tree plus exact `v*` tag forces `BT_VERSION_GIT` to empty.

## `sources/babeltrace/src/lib/assert-cond-base.h`
- Purpose: defines the low-level library precondition/postcondition assertion macros that log detailed failures and abort.
- Important symbols: `BT_ASSERT_COND_MSG`, `bt_lib_assert_cond_failed()`, `_BT_ASSERT_COND`, `BT_ASSERT_PRE_FROM_FUNC`, `BT_ASSERT_PRE`, `BT_ASSERT_POST`, and their `BT_DEV_MODE` variants.
- Dependencies: requires logging support to be included first (`BT_LIB_LOG_SUPPORTED`), uses `bt_lib_log()` and common “use expr” macros.
- Integration role: foundational assertion layer used by higher-level condition macros in `assert-cond.h` and by library code performing API-contract enforcement.
- Risks: these assertions are fatal, not recoverable error returns; misuse in non-API/internal fast paths can turn programmer mistakes into hard aborts.
- Study notes: the ID-suffix mechanism is important because it creates stable condition identifiers for debugging and documentation.

## `sources/babeltrace/src/lib/assert-cond.c`
- Purpose: implements formatting and fatal reporting of failed library conditions.
- Important symbols: `format_cond_id()` and `bt_lib_assert_cond_failed()`.
- Dependencies: GLib strings, common abort/assert utilities, library logging.
- Integration role: turns macro-level failed pre/postconditions into standardized multi-line fatal logs with condition ID, function, and formatted error text.
- Risks: assumes function names start with `bt_` when generating condition IDs; violating that convention will trigger an internal assert.
- Study notes: condition IDs normalize function names by stripping `bt_` and converting `_` to `-`, which is useful when matching logs to API functions.

## `sources/babeltrace/src/lib/assert-cond.h`
- Purpose: provides the large catalog of typed precondition/postcondition macros used across the public library implementation for objects, field classes, messages, values, MIP versions, and more.
- Important symbols: `BT_ASSERT_PRE_NON_NULL`, `BT_ASSERT_PRE_VALID_INDEX`, `BT_ASSERT_PRE_NO_ERROR`, many object-specific aliases (`BT_ASSERT_PRE_TRACE_NON_NULL`, `BT_ASSERT_PRE_SC_NON_NULL`, etc.), type assertions for field classes/messages/values, and `BT_DEV_MODE` hot/non-null variants.
- Dependencies: base assertion macros, public/internal IR types, error helpers, common type-string helpers.
- Integration role: centralizes API contract wording and IDs so call sites remain short but produce consistent diagnostics.
- Risks: macro surface is very large and strongly coupled to internal struct layouts and enum values; incorrect use can generate misleading condition IDs or evaluate arguments with side effects if callers are careless.
- Study notes: this file is best treated as a reference catalog; when reading another library source file, resolve any `BT_ASSERT_PRE_*` macro here to understand its actual condition and failure message.

## `sources/babeltrace/src/lib/babeltrace2.c`
- Purpose: exposes simple exported version-query functions for the public Babeltrace 2 library.
- Important symbols: `bt_version_get_major/minor/patch`, `bt_version_get_development_stage`, `bt_version_get_vcs_revision_description`, `bt_version_get_name`, `bt_version_get_name_description`, `bt_version_get_extra_name`, `bt_version_get_extra_description`, `bt_version_get_extra_patch_names`.
- Dependencies: generated/common version macros from `common/version.h`.
- Integration role: final public surface consuming the macros produced partly by `gen-version-i.sh`.
- Risks: empty-string macros are normalized to `NULL`, so callers must handle nullability rather than expecting empty strings.
- Study notes: this file is intentionally thin; the interesting behavior is in build-time macro generation, not here.

## `sources/babeltrace/src/lib/current-thread.c`
- Purpose: manages per-thread library error state and provides exported helpers to append error causes from different actor types.
- Important symbols: thread-local `thread_error`, `bt_current_thread_take_error`, `bt_current_thread_clear_error`, `bt_current_thread_move_error`, internal `try_create_thread_error()`, and four `bt_current_thread_error_append_cause_from_*()` variants.
- Dependencies: thread-local storage, error object creation/destruction/append APIs, library assertion macros, function-status codes, public actor types (`component`, `component class`, `message iterator`).
- Integration role: this is the plumbing that lets library code accumulate structured error causes on the current thread before surfacing them to API users.
- Risks: thread-local state means ownership must be moved/cleared carefully; append helpers create the thread error lazily, so allocation failure converts ordinary reporting into memory-error status; functions assume callers obey actor-type-specific contracts.
- Study notes: the “take/move/clear” trio defines the lifetime protocol; many assertion macros in `assert-cond.h` also consult this thread-local error to enforce no-error pre/postconditions.
