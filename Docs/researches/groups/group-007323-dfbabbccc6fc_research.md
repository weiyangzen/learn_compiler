## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app.cpp`
Purpose: core sessiond-side lifecycle manager for traced UST applications. It owns registration/unregistration flows, per-app hash tables, owner-id allocation/reclamation, notify-socket handling, event notifier rule synchronization, metadata pushing, and app-side schema registration callbacks for channels/events/enums.

Important symbols/configuration: `ust_app_ht`, `ust_app_ht_by_sock`, `ust_app_ht_by_notify_sock`, `ust_app_ht_by_owner_id` are the global lookup tables; `pending_owner_id_reclamations` delays reuse of 32-bit owner IDs until consumer acks reclamation; `owned_locked_trace_class` and `get_locked_trace_class()` couple shared ownership with mutex locking for metadata/trace-class safety; `ust_app_create()`, `ust_app_add()`, `ust_app_unregister()`, `ust_app_unregister_by_socket()`, `ust_app_clean_list()` define the main app lifetime; `ust_app_recv_notify()` dispatches ABI notify commands; `ust_app_push_metadata()` is the critical consumer metadata bridge and explicitly drops the trace-class lock around `consumer_push_metadata()` to avoid lock inversion.

Dependencies/integration: heavily tied to liblttng-ust control ABI (`lttng_ust_ctl_*`), URCU/hash-table primitives, `ust::app_command_socket`, `ust::app_session::get_trace_class()`, the notification thread, consumer daemons, and `ust::domain_orchestrator::on_app_departure()`. The notify handlers also depend on `app.objd_registry` to resolve UST object descriptors back to app sessions/channels without session-lock lookups.

Risks: concurrency is the main hazard. Correctness depends on RCU grace periods before closing sockets/freeing app state, reference-counted `ust_app_get()/put()`, and strict lock ordering between session list locks, session locks, trace-class locks, command socket locks, and consumer socket locks. Owner-id allocation uses a static 32-bit counter plus hash-table uniqueness; wraparound is handled but still a rare edge. Metadata push allows overlap/out-of-order fragments and marks metadata closed on failure, so consumer/session races are deliberately tolerated but complex.

Study notes: read this with `ust-app.hpp`, `ust-domain-orchestrator.cpp`, and `ust-consumer.cpp` open. The most important conceptual split is command socket for sessiond→app RPCs, notify socket for app→sessiond schema publication, and consumer socket for sessiond→consumer data-plane setup. The cleanup path is intentionally deferred: socket hash removal drops the last app ref, which enqueues async unregister/destroy work, which then schedules `call_rcu()` teardown.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app.hpp`
Purpose: public sessiond-side declaration of UST application state and APIs. It defines the `ust::app` object shape, registration message abstraction, event notifier rule record, global hash table externs, and build-time stubs when liblttng-ust control support is absent.

Important symbols/configuration: `ust_register_msg` normalizes registration payloads and maps raw socket type to `CMD`/`NOTIFY`; `ust_app_event_notifier_rule` stores trigger ref, token, filter, exclusion, and delayed RCU free state; `lttng::sessiond::ust::app` carries refcount, sockets, ABI/version, object-descriptor registry, owner ID, event notifier resources, and per-app notifier-rule hash table; `ctl_field_quirks()` is ABI-dependent compatibility logic.

Dependencies/integration: includes the app command socket wrapper, app-session types, trace-class types, UST field quirks, consumer declarations, and event-notifier error-accounting support. The formatter specialization is used for structured logging throughout the implementation. `#ifdef HAVE_LIBLTTNG_UST_CTL` splits full runtime behavior from no-UST stubbed builds.

Risks: this header exposes many lifetime-sensitive fields directly, so invariants live mostly in `.cpp` code rather than through encapsulation. Several members are raw pointers or raw hash table nodes, meaning correct ownership depends on teardown ordering and RCU discipline outside the type itself.

Study notes: `app` is the crossroad object for almost every UST path. The most useful fields to track while reading the implementation are `ref`, `command_socket`, `notify_sock`, `objd_registry`, `owner_id_n`, and `event_notifier_group`.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-application-abi.hpp`
Purpose: tiny type wrapper for app bitness/ABI classification used in UST orchestrator maps and formatting.

Important symbols/configuration: `enum class application_abi : uint8_t { ABI_32 = 32, ABI_64 = 64 }` and its `fmt::formatter` mapping to `"32-bit"` / `"64-bit"` / `"unknown"`.

Dependencies/integration: used by orchestrator per-UID/per-PID map keys and logging, instead of passing naked integers.

Risks: minimal; only implicit risk is that anything outside 32/64 formats as `"unknown"`, so unexpected values won’t hard-fail.

Study notes: this file matters mainly because orchestrator keys and consumer grouping distinguish 32-bit and 64-bit apps even when UID/session match.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-clock-class.cpp`
Purpose: builds a sessiond trace clock descriptor backed by liblttng-ust’s process clock callbacks and computes an initial realtime-to-monotonic correlation offset.

Important symbols/configuration: `CLOCK_OFFSET_SAMPLE_COUNT` controls sampling attempts; `sample_clock_read64()`, `sample_clock_frequency()`, `sample_clock_uuid()`, `sample_clock_name()`, `sample_clock_description()` pull UST clock callbacks; `measure_single_clock_offset()` takes paired monotonic samples around `CLOCK_REALTIME`; `measure_clock_offset()` keeps the lowest-latency sample; `ust::clock_class` constructor forwards all values into base `trace::clock_class`.

Dependencies/integration: depends on `<lttng/ust-clock.h>` callback getters plus common exception/time helpers. It is effectively the UST-specific adapter that materializes metadata clock properties used by trace classes.

Risks: offset estimation is approximate and assumes lowest measurement latency is best. Failures in callback lookup or UUID parsing throw exceptions, so clock initialization is not best-effort.

Study notes: the code is straightforward; the subtlety is why offset can be negative and why multiple samples are taken. This is metadata-generation support, not runtime packet timestamp conversion logic.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-clock-class.hpp`
Purpose: declaration of the UST-specific `clock_class` subclass.

Important symbols/configuration: single public constructor `clock_class()` inheriting `trace::clock_class`.

Dependencies/integration: thin interface layer between generic trace clock modeling and UST-specific sampling logic in `ust-clock-class.cpp`.

Risks: none in the header itself.

Study notes: this file exists mainly to keep UST clock acquisition separate from generic trace metadata types.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-consumer.cpp`
Purpose: sessiond-to-consumer bridge for UST channels, streams, and metadata. It serializes channel creation requests, retrieves created objects/streams from consumers, passes them to applications, destroys channels, and services consumer metadata pull requests.

Important symbols/configuration: `ask_channel_creation()` builds `lttcomm_consumer_msg` from `recording_channel_configuration`, including overwrite mode, timers, preallocation, tracefile sizing, blocking policy, trace paths, and automatic memory reclamation settings; `ust_consumer_ask_channel()` extracts the trace-class channel ID before taking the consumer socket lock to preserve lock ordering; `ust_consumer_get_channel()` receives one channel object plus N streams and pre-reserves `ua_chan->streams` to avoid throwing while the socket lock is held; `ust_consumer_send_channel_to_ust()` injects the app owner ID into the UST channel object; `ust_consumer_metadata_request()` resolves a trace class from the global index and delegates to `ust_app_push_metadata()`.

Dependencies/integration: depends on consumer daemon protocol helpers, `app_session`/`app_channel`/`app_stream`, `ust-trace-class-index`, trace chunk APIs, and the common consumer socket model. It is the transport layer that the UST domain orchestrator uses to realize actual consumer-side buffers.

Risks: lock ordering is explicitly delicate. The code avoids taking app-command-socket locks from destructors while holding consumer socket locks, and it avoids trace-class lock acquisition under consumer lock. Path creation and metadata ordering are also significant: metadata channels must be created after data channels for consumer/relayd expectations.

Study notes: read this together with orchestrator `_create_channel_per_uid/_per_pid()` and `ust_app_push_metadata()`. The key mental model is three-stage setup: ask consumer to create buffers, fetch channel/streams back from consumer, then forward them to the app tracer.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-consumer.hpp`
Purpose: declarations for the UST consumer bridge APIs.

Important symbols/configuration: exposes `ust_consumer_ask_channel`, `ust_consumer_get_channel`, `ust_consumer_destroy_channel`, `ust_consumer_send_stream_to_ust`, `ust_consumer_send_channel_to_ust`, and conditionally `ust_consumer_metadata_request()`.

Dependencies/integration: includes `ust-app.hpp` and trace chunk support; consumers are invoked from orchestrator/app-session code rather than directly from generic session logic.

Risks: stubbed `-ENOSYS` behavior under `!HAVE_LIBLTTNG_UST_CTL` means callers must already be in a configuration where UST support is gated correctly.

Study notes: header is thin; most real behavior is in `.cpp`. It primarily marks the seam between orchestration logic and the consumer transport layer.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-domain-orchestrator.cpp`
Purpose: central runtime orchestrator for a recording session’s UST domain. It owns per-session UST state, synchronizes traced apps with channel/event/context/tracking configuration, manages per-UID vs per-PID trace classes and stream groups, controls start/stop/rotate/clear/snapshot flows, and bridges high-level session commands to app and consumer actions.

Important symbols/configuration: `_make_ust_context_attr()` maps config context types to `lttng_ust_context_attr`; constructor stores consumer output and shared-memory roots; `_find_or_create_per_uid_trace_class()` / `_find_or_create_per_pid_trace_class()` populate trace-class maps and global `ust-trace-class-index`; `_find_or_create_app_session()` constructs per-app runtime state and output paths; `_create_channel_per_uid()` shares consumer buffers across same `(uid, abi)` apps, while `_create_channel_per_pid()` creates app-private buffers; `_synchronize_all_channels()` and `synchronize_app()` apply channel/event/context config; `start()`, `stop()`, `rotate()`, `clear()`, `open_packets()`, `record_snapshot()`, `regenerate_metadata()`, and `reclaim_channel_memory()` implement session operations across the owned consumer stream groups.

Dependencies/integration: depends on config-layer channel/event/context objects, `ust-app` lifecycle, `ust-consumer`, `ust-app-channel`, `ust-app-event`, `ust-app-session`, notification thread commands, the pending memory reclamation registry, and the global trace-class index. This file is the new higher-level replacement for scattered legacy UST helper flows.

Risks: complex state machine plus mixed ownership modes. Correctness depends on session lock protection for `_app_sessions` and map mutations, RCU-protected app iteration, consistent consumer-key/trace-class metadata tracking, and cleanup symmetry on exceptions. Per-UID and per-PID behavior diverge significantly; bugs can hide in one branch only. Pointer-identity keys for channel configs/event configs assume stable config object lifetimes.

Study notes: the most valuable reading path is `create_channel()` → `synchronize_app()` → `_find_or_create_app_session()` → `_create_app_channel()` → `_create_channel_per_uid/_per_pid()`. The other major concept is that the orchestrator owns long-lived session-level structures, while `ust-app.cpp` owns application registration and teardown plumbing.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-domain-orchestrator.hpp`
Purpose: declaration of the UST session-domain orchestrator, its exceptions, ownership model, public control surface, and internal indexing structures.

Important symbols/configuration: custom exception types/macros such as `buffer_type_mismatch`, `event_enable_failure`, `metadata_regeneration_unsupported`; public operations mirror session lifecycle and configuration verbs; internal maps distinguish per-UID trace classes/stream groups from per-PID trace classes/stream groups; `_consumer_stream_group_descriptor` abstracts both data and metadata channels for bulk operations; stub class under `!HAVE_LIBLTTNG_UST_CTL` aborts if reached.

Dependencies/integration: inherits generic `sessiond::domain_orchestrator`; includes recording-channel config, UST stream-group and trace-class types, and command-layer result structs. This header defines the architectural boundary that other session code targets.

Risks: interface is broad and stateful, so misuse of lock preconditions or ownership assumptions would surface only in implementation. The stub build path compiles but intentionally aborts, so runtime selection must remain correct.

Study notes: this header is worth reading before the `.cpp` because it explains the split between per-UID and per-PID maps and documents several important invariants in comments.

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-event-class.cpp`
Purpose: UST-specific event-class constructor/destructor glue layered on top of the generic trace event-class model.

Important symbols/configuration: `ust::event_class` constructor forwards ID, stream-class ID, loglevel, name, model URI, and a payload `structure_type` to base `trace::event_class`, then stores UST session/channel object descriptors plus signature and initializes RCU hash/list nodes; `event_class_destroy()` is a simple `delete` helper intended for post-hash-removal RCU paths.

Dependencies/integration: depends on generic trace field/type classes and URCU node initialization. It is the representation used when app notify paths register events into a trace class.

Risks: destruction comments make clear that hash-table removal and RCU grace timing are external responsibilities; using `event_class_destroy()` too early would race readers.

Study notes: small file, but it explains how UST-specific runtime identifiers (`session_objd`, `channel_objd`, `signature`) are attached to otherwise generic event metadata.
