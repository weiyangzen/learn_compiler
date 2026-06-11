## `sources/lttng-tools/src/bin/lttng-sessiond/ust-event-class.hpp`
- Purpose: declares `lttng::sessiond::ust::event_class`, the UST-side specialization of `trace::event_class`, representing an event definition registered by a tracer and indexed inside the session daemon.
- Important symbols: constructor captures event `id`, `stream_class_id`, UST object descriptors (`session_objd`, `channel_objd`), `name`, `signature`, payload `fields`, `loglevel_value`, and optional `model_emf_uri`; `_metadata_dumped` tracks whether metadata was already emitted; `_node`/`_head` embed LFHT + RCU hooks.
- Dependencies/integration: inherits from generic trace schema classes via `event-class.hpp`/`field.hpp`; participates in `ust-stream-class` hash tables and RCU destruction; `fmt::formatter` serializes identity fields for diagnostics.
- Risks/study notes: object lifetime is intentionally non-copyable/non-movable because hash-table/RCU embedding makes relocation unsafe; matching comments mention `<event_name/signature>`, but actual comparison logic lives elsewhere and should be studied with `ust-stream-class.cpp`.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-event-notifier-notification.cpp`
- Purpose: implements fixed-header reads for UST event notifier notifications arriving on a monitoring pipe.
- Important symbols: `read_event_notifier_notification_header(int pipe_fd)` reads `lttng_ust_abi_event_notifier_notification`, then returns `{ token, capture_buf_size }` as `nonstd::optional`.
- Dependencies/integration: depends on `lttng_read()` for pipe IO, `PERROR` logging, and the UST ABI struct from `<lttng/ust-ctl.h>`; caller is expected to drain the variable-size capture payload afterward.
- Risks/study notes: short reads are treated as hard failures; correctness assumes pipe writes are `< PIPE_BUF` and therefore atomic, which is stated in comments but enforced elsewhere.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-event-notifier-notification.hpp`
- Purpose: declares the notification header DTO and the helper API used by the notification thread.
- Important symbols: `event_notifier_notification_header { uint64_t token; std::size_t capture_buf_size; }`; `read_event_notifier_notification_header()` is compiled only when `HAVE_LIBLTTNG_UST_CTL` is enabled.
- Dependencies/integration: uses `vendor/optional.hpp`; the `#ifdef` boundary isolates UST-control-dependent code from unsupported builds.
- Risks/study notes: the no-UST fallback aborts unconditionally, so any call path reaching it is a logic/configuration bug rather than a recoverable runtime condition.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-field-convert.cpp`
- Purpose: converts arrays of `lttng_ust_ctl_field` ABI descriptors into the session daemon’s internal trace schema (`trace::field` / `trace::type`).
- Important symbols/configuration: `session_attributes` carries enum lookup and native byte order; the central dispatcher is `create_type_from_ust_ctl_fields()`, with helpers for integer, float, enum, string, array, sequence, struct, variant, and blob types; `create_fields_from_ust_ctl_fields()` drives whole-array conversion.
- Dependencies/integration: tightly coupled to `ust-registry` enum lookup, `ust-trace-class` ABI/byte order, `ust-field-quirks` compatibility flags, and the internal trace model types; legacy and nestable UST ABI shapes are both supported.
- Risks: conversion is exception-heavy and protocol-strict: missing null terminators, unknown encodings/bases, wrong selector types, invalid nesting, or unsupported non-empty structs all raise protocol errors; several helpers assume only flat field lookup because UST can express only empty structs here.
- Study notes: implicit field publication is important, especially for legacy sequences that synthesize a hidden length field before the visible sequence field; variant decoding relies on prior selector-field publication and optionally tolerates underscore-prefixed enum mappings for older ABI versions.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-field-convert.hpp`
- Purpose: public declaration for converting UST ABI fields into internal trace fields.
- Important symbols: `create_trace_fields_from_ust_ctl_fields(...)` takes a `ust::trace_class`, raw field array/count, lookup root, and optional `ctl_field_quirks`.
- Dependencies/integration: bridges sessiond’s UST trace-class context into the decoder implemented in `ust-field-convert.cpp`.
- Risks/study notes: the function contract implies conversion depends on trace-class state, especially enumeration registration and ABI byte order.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-field-quirks.hpp`
- Purpose: defines compatibility flags for decoding older or irregular UST field encodings.
- Important symbols: `enum class ctl_field_quirks` currently only exposes `UNDERSCORE_PREFIXED_VARIANT_TAG_MAPPINGS`; bitwise `operator&` and `operator|` are provided.
- Dependencies/integration: consumed by field-conversion logic, especially variant choice/name matching.
- Risks/study notes: flags are plain bitmasks over `unsigned int`; there is no `operator!`/helper API, so callers use explicit `static_cast<bool>(quirks & FLAG)` patterns.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-map-group.cpp`
- Purpose: implements UST map-group creation and local operations over UST counters backing map channels.
- Important symbols/configuration: `bitness_from_value_type()` maps config value types to `lttng_ust_ctl_counter_bitness`; `to_tracer_coalesce_hits()` maps update policy; `map_group::create_from_config()` allocates per-CPU shm fds, creates a local counter, builds app-visible counter handles, then per-CPU handles.
- Dependencies/integration: depends on `map_channel_configuration`, `ust_object_data`, shared-memory helpers, and `lttng_ust_ctl_*counter*` APIs; returned `map_group` stores both sessiond-local and app-facing counter representations.
- Risks: fd ownership transfer is subtle and guarded with `scope_exit`; counter index out-of-range is translated from `-EOVERFLOW`; unsupported enum cases `abort()`, so config invariants must hold before entry.
- Study notes: `aggregate_element()` and `clear_element()` are local mmap-backed operations, not app RPCs; the design intentionally splits local counter state from app-side object handles.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-map-group.hpp`
- Purpose: declares the UST-specific `map_group` runtime wrapper around `sessiond::map::group<ust_object_data>`.
- Important symbols: `local_counter_uptr` RAII-manages `lttng_ust_ctl_daemon_counter`; methods expose config, app counter handle duplication, per-CPU handle duplication, aggregate, and clear operations.
- Dependencies/integration: references `config::map_channel_configuration`; uses `ust_object_data` for wire-format object handles sent to applications.
- Risks/study notes: comments document an important dual-reference model: `_local_counter` owns local shared-memory mappings while `_app_counter_handle` and base `maps()` entries are transport objects for app installation and attachment.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-object-data.cpp`
- Purpose: implements move-only RAII ownership for `lttng_ust_abi_object_data`.
- Important symbols: constructor takes raw ownership, `duplicate()` calls `lttng_ust_ctl_duplicate_ust_object_data()`, `release()` transfers raw ownership, `_cleanup()` releases via `lttng_ust_ctl_release_object(-1, _obj)` then `free()`.
- Dependencies/integration: used by stream groups, map groups, and likely other UST object lifetimes; treats `-EPIPE` and `-LTTNG_UST_ERR_EXITING` as tolerated cleanup races.
- Risks/study notes: cleanup always uses socket fd `-1`, reflecting objects that may outlive originating apps; duplication failure throws POSIX-style exceptions, so callers must be exception-safe around transport-object fanout.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-object-data.hpp`
- Purpose: declares the move-only RAII wrapper for UST object-data pointers.
- Important symbols: `duplicate()`, `get()`, `release()`, deleted copy operations, private `_cleanup()`.
- Dependencies/integration: wraps objects obtained from UST consumer-side APIs and later resent to apps in per-UID sharing flows.
- Risks/study notes: comments clarify this is not generic ownership: release must inform UST via `lttng_ust_ctl_release_object()` before freeing memory.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-registry.cpp`
- Purpose: implements core UST registry utilities for trace-class creation, enum materialization, event destruction, and equality semantics.
- Important symbols: `mappings_from_ust_ctl_entries()` compacts ABI enum entries into internal mapping sets; `registry_typed_enum` constructor stores shared mappings; `ust_stream_class_destroy_event()` removes an event from a channel hash table and schedules RCU destruction; `ust_trace_class_per_uid_create()` / `_per_pid_create()` are exception-to-nullptr factory wrappers.
- Dependencies/integration: bridges UST ABI enum entry arrays to internal `typed_enumeration_type`; depends on `ust-event-class`, `ust-trace-class-pid/uid`, notification thread linkage, and RCU/hashtable utilities.
- Risks/study notes: enum equality explicitly ignores `id`, allowing pre-id structural deduplication; factories log and return `nullptr` on exception instead of propagating; explicit template instantiations prevent accidental incomplete instantiation from headers.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-registry.hpp`
- Purpose: declares registry-side enum abstractions plus public trace-class and event-destruction factory APIs.
- Important symbols: abstract `registry_enum` with `name`, `signedness`, `id`, LFHT node, and RCU head; templated `registry_typed_enum`; `registry_signed_enum`/`registry_unsigned_enum` aliases; factory functions for per-UID/per-PID trace classes.
- Dependencies/integration: intentionally forward-declares `lttng_ust_ctl_enum_entry` to keep this header buildable without including `<lttng/ust-ctl.h>` in always-built translation units.
- Risks/study notes: `const_rcu_protected_reference` couples object access to an RCU read lock; header comments around `extern template` are important for ABI/build hygiene.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-sigbus.cpp`
- Purpose: exports sessiond-side UST SIGBUS handling glue.
- Important symbols: `DEFINE_LTTNG_UST_SIGBUS_STATE()` emits exported UST SIGBUS state; `lttng_ust_handle_sigbus(void *address)` delegates to `lttng_ust_ctl_sigbus_handle`.
- Dependencies/integration: tied directly to liblttng-ust control/sigbus support and likely used around mmap-backed buffer access.
- Risks/study notes: minimal wrapper; correctness mostly depends on external signal-handling setup and ABI expectations.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-sigbus.hpp`
- Purpose: declares the SIGBUS handler shim with a no-op fallback when UST ctl support is absent.
- Important symbols: `lttng_ust_handle_sigbus(void *address)`.
- Dependencies/integration: compile-time `HAVE_LIBLTTNG_UST_CTL` gate mirrors the `.cpp` implementation.
- Risks/study notes: fallback silently ignores SIGBUS addresses, so any caller expecting real recovery semantics must ensure the UST-enabled build path.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-class.cpp`
- Purpose: implements UST stream-class/channel schema management, including event deduplication, event-id allocation, and synthetic CTF header/context generation.
- Important symbols/configuration: LFHT hash/match helpers compare event name, log level, payload, and model URI; `create_event_header()` builds compact/large CTF event-record headers with enum+variant layout; `create_packet_context()` builds standard packet fields and conditionally includes `cpu_id` for per-CPU buffers; `add_event()` inserts or reuses `event_class` objects.
- Dependencies/integration: depends on generic trace schema types, `recording_channel_configuration` buffer-allocation policy, RCU hash tables, and `ust-event-class`; callbacks notify the owning trace class when a channel becomes registered or an event is added.
- Risks: event uniqueness comment mentions name/signature, but runtime matching also includes log level, payload, and model URI while ignoring `signature`; per-UID mode reuses existing events, per-PID treats duplicates as invalid input; event-id exhaustion is explicitly guarded.
- Study notes: `event_context()` is only valid after registration; `_accept_on_event_classes()` sorts by event id before visitor emission, which stabilizes metadata ordering despite hash-table storage.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-class.hpp`
- Purpose: declares the UST specialization of `trace::stream_class`.
- Important symbols: constructor wires buffer-allocation policy, ABI, default clock class, and two callbacks; `add_event()`, `event_context()` setter/getter, registration state, public LFHT/RCU fields, and event-id counter.
- Dependencies/integration: embedded in `ust::trace_class`; public hash-table members are used by registry destruction code and RCU helpers.
- Risks/study notes: class is deliberately immobile due to embedded hash/RCU members and callback-owned state; comments state `_events` requires RCU read-side protection.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-group.cpp`
- Purpose: implements a thin runtime holder for one UST stream group/channel object plus its related schema/config references.
- Important symbols: constructor stores `consumer_key`, `channel_object`, config, `trace_class`, and `stream_class`; accessors expose duplication and a `_sent_to_consumer` lifecycle bit.
- Dependencies/integration: extends generic `stream_group<ust_object_data>` and is used to tie consumer objects to trace metadata generation state.
- Risks/study notes: state is mostly passive; correctness depends on referenced `trace_class`/`stream_class` outliving the stream group.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-group.hpp`
- Purpose: declares the UST stream-group runtime model and documents its per-UID vs per-PID semantics.
- Important symbols: `duplicate_channel_object()`, `mark_sent_to_consumer()`, config/trace/stream accessors.
- Dependencies/integration: uses `ust_object_data` as the channel object transport wrapper and inherits stream-instance management from the generic base.
- Risks/study notes: comments are the key value here, explaining that per-PID groups may not centrally own stream objects even though they still track consumer/channel identity.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-index.cpp`
- Purpose: implements a thread-safe lookup index from consumer-request keys to `trace_class` shared pointers.
- Important symbols: separate maps for per-UID and per-PID flows, each guarded by `_mutex`; `add_*`, `remove_*`, and `find_*` methods are direct lock-and-map operations.
- Dependencies/integration: used to resolve metadata requests without taking broader session locks.
- Risks/study notes: simple overwrite semantics mean duplicate registration replaces previous entries; shared ownership in the maps prevents immediate destruction while a lookup result is in use.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-index.hpp`
- Purpose: declares the metadata lookup index and documents why it exists.
- Important symbols/configuration: `_per_uid_key` combines `(recording_session_id, abi_bitness, app_uid)`; `_per_uid_key_hasher` uses a golden-ratio combine; per-PID key is just `app_session_id`.
- Dependencies/integration: designed around consumer daemon metadata request message fields and orchestrator registration/unregistration points.
- Risks/study notes: comments explicitly call out deadlock avoidance with consumer metadata pulls and the inability to derive an `ltt_session` from per-PID session ids.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-pid.cpp`
- Purpose: implements the per-PID flavor of UST trace classes.
- Important symbols: constructor snapshots app patchlevel, pid, procname, and registration time, then generates metadata under `_lock`; `buffering_scheme()` returns `LTTNG_BUFFER_PER_PID`.
- Dependencies/integration: extends `ust::trace_class` and enriches environment metadata via `accept(...)`.
- Risks/study notes: metadata regeneration depends on the initial app snapshot, not live app state; environment fields include both `tracer_buffering_id` and `vpid`, which are the same underlying pid here but serve different schema roles.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-pid.hpp`
- Purpose: declares the per-PID trace-class specialization.
- Important symbols: stored app-derived fields are `_tracer_patch_level_version`, `_vpid`, `_procname`, `_app_creation_time`.
- Dependencies/integration: constructor requires a `ust::app` object to seed environment metadata.
- Risks/study notes: immutable captured fields indicate the class models the first app registration snapshot rather than a mutable per-process view.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-uid.cpp`
- Purpose: implements the per-UID flavor of UST trace classes.
- Important symbols: stores `_tracing_uid`, generates metadata during construction, and returns `LTTNG_BUFFER_PER_UID` from `buffering_scheme()`.
- Dependencies/integration: extends `ust::trace_class`; environment visitor adds only `tracer_buffering_id`.
- Risks/study notes: compared to per-PID, environment augmentation is intentionally smaller because process identity is not part of the shared-buffer key.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-uid.hpp`
- Purpose: declares the per-UID trace-class specialization.
- Important symbols: constructor parameters include `tracing_uid`; private state is just `_tracing_uid`.
- Dependencies/integration: fits the same base-class API as the per-PID specialization.
- Risks/study notes: the small surface emphasizes that most behavior lives in the common `ust::trace_class` base.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class.cpp`
- Purpose: implements the central UST trace-class: metadata accumulation/emission, channel and enum registries, packet-header schema, and lifecycle teardown.
- Important symbols/configuration: constructor initializes UUID, optional shm-backed metadata file, `_channels`, `_enums`, `_clock`, `_metadata_generating_visitor`, and packet header; `_create_packet_header()` defines magic/uuid/stream ids; `add_channel()` creates `ust::stream_class` with callbacks that serialize metadata on registration/event addition; `create_or_find_enum()` deduplicates enums structurally and assigns ids; `regenerate_metadata()` resets clock + metadata and re-runs visitor generation.
- Dependencies/integration: integrates filesystem helpers (`run_as_*`), RCU hash tables, notification thread channel removal, CTF/TSDL visitors, stream-class callbacks, and enum lookup used by field conversion.
- Risks: teardown sequencing is delicate: channels and enums are removed from LFHTs and freed via RCU; metadata buffer growth guards overflow but uses raw `realloc`/`memcpy`; `enumeration()` acquires an RCU read lock and returns a lock-carrying reference, so callers must respect that lifetime model.
- Study notes: metadata can be emitted both to consumerd and to a crash-recovery file under `--shm-path`; `_used_channel_id` versus `_next_channel_id` is a subtle two-counter scheme preventing overflow while keeping ids monotonic.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class.hpp`
- Purpose: declares the abstract UST trace-class base shared by per-UID and per-PID modes.
- Important symbols: `locked_ref` RAII lock handle, `add_channel()`, `channel()`, `remove_channel()`, enum registration/lookup, `regenerate_metadata()`, packet-header accessor, and many exposed metadata/consumer state fields.
- Dependencies/integration: extends generic `trace::trace_class`; public `_lock`, metadata counters, and metadata key/closed flags are part of cross-module orchestration.
- Risks/study notes: the header exposes a large amount of mutable internal state, so callers rely on convention and comments for synchronization; comments also define lock nesting rules and the dual-output metadata behavior for shm-path tracing.

## `sources/lttng-tools/src/bin/lttng-sessiond/utils.cpp`
- Purpose: provides small sessiond utility functions used across command/thread/session code.
- Important symbols: `notify_thread_pipe()` writes a single-byte wakeup token, `loglevels_match()` compares loglevel types and optionally values, `session_get_base_path()` / `consumer_output_get_base_path()` derive output roots.
- Dependencies/integration: uses `lttng_write`, `PERROR`, session/consumer structs from other headers.
- Risks/study notes: `notify_thread_pipe()` silently succeeds on invalid pipes (`wpipe < 0`); `loglevels_match()` is intentionally strict except for the special “all” type.

## `sources/lttng-tools/src/bin/lttng-sessiond/utils.hpp`
- Purpose: declares the small utility API used by sessiond code.
- Important symbols: `notify_thread_pipe`, `loglevels_match`, and `consumer_output_get_base_path`; `get_home_dir()` is declared here but not implemented in the provided slice.
- Dependencies/integration: forward-declares `lttng_ht` and `consumer_output`.
- Risks/study notes: this header is intentionally thin; missing implementations elsewhere should be expected for non-visible declarations.

## `sources/lttng-tools/src/bin/lttng/Makefile.am`
- Purpose: Automake definition for building the `lttng` CLI binary.
- Important symbols/configuration: sets `INSTALL_BIN_PATH`, conditionally includes embedded help headers, lists `lttng_SOURCES`, and links against `liblttng-ctl`, several common internal libs, `argpar`, and `popt`.
- Dependencies/integration: `INSTRUMENT_LTTNG_CLIENT` adds `UST_CFLAGS` and `DL_LIBS`, indicating optional self-instrumentation support in the client binary.
- Risks/study notes: source ordering shows command split by subcommand file; build behavior depends on feature toggles `EMBED_HELP` and `INSTRUMENT_LTTNG_CLIENT`.

## `sources/lttng-tools/src/bin/lttng/command.hpp`
- Purpose: central CLI command declarations, shared macros, and error-code definitions.
- Important symbols/configuration: `DECL_COMMAND` macro declares `cmd_*` entry points; `SHOW_HELP` / `SHOW_HELP_THROW` wrap embedded-help dispatch; `cmd_error_code` enumerates command result classes; `cmd_struct` maps names to function pointers.
- Dependencies/integration: includes CLI config/exception/utils helpers plus `lttng/lttng.h`; used by individual command implementation files.
- Risks/study notes: help behavior differs materially depending on `LTTNG_EMBED_HELP`; command implementations are expected to return `cmd_error_code`-compatible ints.

## `sources/lttng-tools/src/bin/lttng/commands/add_context.cpp`
- Purpose: implements `lttng add-context`, including option parsing, domain selection, context-type decoding, MI output, and the actual `lttng_add_context()` calls.
- Important symbols/configuration: large static `ctx_opts[]` table maps user-visible strings to ABI context ids and perf encodings; `get_context_type()` supports built-in contexts, raw perf specs (`perf:cpu|thread:raw:rNNN:name`), and application contexts (`$app.provider:ctx`); `populate_context()` fills `lttng_event_context`; `cmd_add_context()` handles popt parsing and cleanup.
- Dependencies/integration: uses `popt`, liblttng control APIs, MI writer helpers, linked-list utilities from URCU, and global CLI state such as `lttng_opt_mi`.
- Risks: global/static option variables and global `ctx_type_list`, `handle`, `writer` make this command non-reentrant; parsing logic is strict and string-heavy, with manual allocation/free paths for app contexts and raw perf names; domain selection aborts if internal invariants fail.
- Study notes: the command can add multiple `-t` contexts in one invocation by accumulating a list; hidden backward-compat perf aliases remain accepted but are omitted from help output.
