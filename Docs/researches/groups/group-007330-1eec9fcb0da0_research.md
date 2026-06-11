## `sources/lttng-tools/src/common/consumer/consumer.cpp`
- Core implementation of the consumer daemon’s runtime: owns global channel/stream/relayd state, sessiond command handling, poll threads, trace-chunk lifecycle, relayd I/O, rotation, cleanup, and snapshot/clear operations.
- Important globals/symbols:
  - `the_consumer_data`, `metadata_ht`, `data_ht`, `consumer_quit`, `data_consumption_paused`.
  - Thread-facing helpers like `notify_thread_lttng_pipe()`, `notify_channel_pipe()`, `read_channel_pipe()`, `update_poll_events()`.
  - Lifecycle functions: `consumer_allocate_channel()`, `consumer_add_channel()`, `consumer_del_channel()`, `consumer_add_data_stream()`, `consumer_add_metadata_stream()`, `consumer_del_metadata_stream()`, `consumer_destroy_relayd()`.
  - I/O paths: `lttng_consumer_on_read_subbuffer_mmap()`, `lttng_consumer_on_read_subbuffer_splice()`, `lttng_consumer_read_subbuffer()`.
  - Thread entrypoints: `consumer_thread_metadata_poll()`, `consumer_thread_data_poll()`, `consumer_thread_channel_poll()`, `consumer_thread_sessiond_poll()`.
  - Rotation/chunking: `lttng_consumer_rotate_*`, `lttng_consumer_create_trace_chunk()`, `lttng_consumer_close_trace_chunk()`.
- Dependencies are broad and define the integration surface: URCU hash tables/iteration, relayd protocol helpers, kernel/UST consumer backends, trace chunk registry, scheduler/timer tasks, sessiond command sockets, index output, and low-level file/socket/pipe operations.
- Integration role:
  - Bridges sessiond control-plane commands into consumer-side objects and worker threads.
  - Dispatches backend-specific work through `the_consumer_data.type` to kernel or UST implementations.
  - Maintains two main consumption loops: metadata poll thread and data poll thread; a third channel poll thread tracks UST channel closure semantics.
  - Coordinates local-file output vs relayd network output, including network sequence numbering and stream registration.
  - Drives rotation and chunk transitions across both local and relayd-backed traces.
- Risks:
  - Very high concurrency complexity: explicit lock ordering, RCU lifetime rules, atomics, and pipe wakeups must stay aligned.
  - “Key stealing” (`steal_stream_key`, `steal_channel_key`) avoids hash collisions but leaves logically dead objects still iterable; easy source of confusion during maintenance.
  - Mixed ownership models: some streams are globally published, others only live on per-channel lists; destruction paths differ.
  - Error handling often converts transport failures into relayd teardown, which is correct operationally but broad in effect.
  - Rotation logic is subtle, especially metadata coherency, empty-packet opening, and sequence-number assumptions for older tracers.
- Study notes:
  - Read this file as four subsystems: object lifecycle, worker threads, output/relayd path, rotation/trace chunks.
  - The `read_subbuffer_ops` callback protocol is central; most backend specialization funnels through it.
  - Locking comments in the header are required context before modifying deletion, timer, or polling code.

## `sources/lttng-tools/src/common/consumer/consumer.hpp`
- Primary public/internal header for the consumer subsystem: defines core structs (`lttng_consumer_channel`, `lttng_consumer_stream`, `consumer_relayd_sock_pair`, local/global context), callback interfaces, and exported operations.
- Important symbols/configuration:
  - Enums for endpoint state, channel output, event loss mode, metadata sync status, subbuffer acquisition status.
  - `lttng_consumer_channel` stores publication state, trace chunk, monitoring/timer state, metadata cache/wait queue, output sizing, lock hierarchy, and UST-specific attributes.
  - `lttng_consumer_stream` stores output FDs, relayd state, metadata state, rotation state, pending reclamation, and the `read_subbuffer_ops` vtable.
  - `lttng_consumer_local_data` contains callback hooks plus command/error/metadata sockets and worker-thread pipes.
  - `lttng_consumer_global_data` owns hash tables and shared process-wide consumer state.
- Dependencies: buffer views, credentials, dynamic arrays, trace chunks, scheduler/task executor, wait queues, sessiond communication structs, optional types, URCU lists, and C/POSIX primitives.
- Integration role:
  - Shared contract between generic consumer logic and backend-specific kernel/UST implementations.
  - Exposes consumer APIs used by command handlers, timer tasks, and stream/channel helpers in adjacent files.
  - Encodes lock nesting requirements directly in field comments; this is effectively part of the subsystem’s safety contract.
- Risks:
  - Structs are large and cross-cutting; changing field semantics can break multiple thread paths.
  - `read_subbuffer_ops` assumes strict lock/ordering guarantees that are only documented here.
  - Duplicate `extern int consumer_quit;` declaration is harmless but suggests header drift.
  - Bitfields and optional state (`pending_metadata_rotation`, metadata coherency flags) make partially-initialized stream states easy to mishandle.
- Study notes:
  - Start with `lttng_consumer_stream` and `read_subbuffer_ops`; that explains how backends plug into the generic polling code.
  - The comments on `streams` vs published hash-table presence are important for teardown reasoning.
  - Treat lock-order comments as normative documentation, not commentary.

## `sources/lttng-tools/src/common/consumer/live-timer-task.cpp`
- Implements the live-session periodic task that checks channel streams and emits live beacons when no consumable data is available.
- Important symbols:
  - Local `check_stream()` uses `pthread_mutex_trylock(&stream.lock)` and inspects `waiting_on_metadata` / `missed_metadata_flush`.
  - `live_timer_task::_run()` holds `the_consumer_data.lock` and `_channel.lock`, skips deleted/error channels, then iterates `channel.get_streams()`.
- Dependencies: consumer core structs, pthread lock helpers, URCU, and the per-stream callback `read_subbuffer_ops.send_live_beacon`.
- Integration role:
  - Timer-side companion to the main data thread; used to keep live viewers progressing even when streams have no payload to consume.
  - Coordinates with metadata wait state to avoid blocking live flushes behind metadata acquisition.
- Risks:
  - Busy retry on `EBUSY` uses `caa_cpu_relax()`; if contention is chronic this becomes spin-heavy.
  - Correctness depends on `waiting_on_metadata`/`missed_metadata_flush` semantics elsewhere.
  - `_run()` assumes `_channel` is still valid and not logically deleted.
- Study notes:
  - This file is intentionally small; the real behavior lives in per-stream `send_live_beacon` callbacks.
  - Compare with monitor/memory-reclaim timer tasks to understand timer-task design style in this subsystem.

## `sources/lttng-tools/src/common/consumer/live-timer-task.hpp`
- Declares `lttng::consumer::live_timer_task`, a `periodic_task` bound to a single `lttng_consumer_channel`.
- Important symbols/configuration:
  - Constructor captures period and channel reference and builds a descriptive task name with channel name/key/session ID.
  - Copy/move disabled; `_channel` stored by reference.
- Dependencies: `consumer.hpp` and scheduler abstractions.
- Integration role:
  - Scheduling wrapper for the live-beacon logic in `live-timer-task.cpp`.
  - Stored in `lttng_consumer_channel::live_timer_task`.
- Risks:
  - Reference member means channel lifetime must outlive the scheduled task.
  - No local synchronization here; relies on caller/runtime to stop tasks before channel reclamation.
- Study notes:
  - Header is straightforward; real behavioral constraints are in channel teardown and task stopping paths in `consumer.cpp`.

## `sources/lttng-tools/src/common/consumer/memory-reclaim-timer-task.cpp`
- Implements periodic memory reclamation over a channel’s streams, either on published streams (monitored channels) or unpublished per-channel stream lists.
- Important symbols:
  - `_run()` locks `_channel.lock`, computes `require_consumed = _channel.monitor`, then calls `consumer_stream_reclaim_memory()` per stream.
  - Accumulates `subbuffers_reclaimed` and `pending_subbuffers_to_reclaim` for logging.
- Dependencies: consumer stream helpers, UST consumer support, URCU filtered iteration over `the_consumer_data.stream_per_chan_id_ht`, and list iteration over `_channel.streams.head`.
- Integration role:
  - Background reclaim path for continuously reclaimed channels / age-based reclaim policies.
  - Complements user-triggered reclamation tracking handled by `pending-memory-reclamation-tracker`.
- Risks:
  - Two enumeration paths depending on `monitor` must stay consistent with publication semantics.
  - Holds channel lock while locking each stream; changes to lock ordering elsewhere could deadlock.
  - Assumes `consumer_stream_reclaim_memory()` is safe under current lock scope and stream visibility model.
- Study notes:
  - The key design split is “monitored => global hash table” vs “unmonitored => channel-local list”.
  - Pending reclaim counts are only logged here; completion notifications are handled elsewhere.

## `sources/lttng-tools/src/common/consumer/memory-reclaim-timer-task.hpp`
- Declares `memory_reclaim_timer_task`, a periodic task that reclaims old subbuffers for a channel.
- Important symbols/configuration:
  - Constructor captures `period`, channel reference, and fixed `_age_limit`.
  - Task name includes channel name/key/session ID and age limit in microseconds.
- Dependencies: `consumer.hpp`, scheduler, `<chrono>`.
- Integration role:
  - Stored on `lttng_consumer_channel::memory_reclaim_timer_task`; scheduled/rescheduled by consumer control paths and the pending-reclamation tracker.
- Risks:
  - Reference lifetime requirements mirror other timer tasks.
  - Age limit is immutable after construction; behavior changes require task replacement or external scheduling policy.
- Study notes:
  - Pair with `pending-memory-reclamation-tracker.*` to understand timer suspension/resumption around explicit reclaim requests.

## `sources/lttng-tools/src/common/consumer/metadata-bucket.cpp`
- Implements an aggregation buffer for metadata subbuffers so incoherent metadata fragments can be combined and flushed only at coherence boundaries.
- Important symbols:
  - `metadata_bucket` stores dynamic `content`, flush callback/data, and `buffer_count`.
  - `metadata_bucket_fill()` appends padded metadata fragments until `buffer->info.metadata.coherent` is true, then synthesizes a combined `stream_subbuffer` and invokes the flush callback.
  - `metadata_bucket_reset()` clears the dynamic buffer and count.
- Dependencies: `stream_subbuffer` metadata layout from `consumer.hpp`, dynamic-buffer helpers, buffer views, logging/macros.
- Integration role:
  - Sits between metadata extraction and output so downstream code can treat grouped metadata as one logical flush unit.
  - Preserves padding rules: intermediate padded subbuffers are accumulated, but padding of the final coherent buffer is trimmed from `subbuf_size`.
- Risks:
  - Assumes `coherent` optional is set and meaningful; code uses `LTTNG_OPTIONAL_GET`.
  - Bucket destruction with remaining content only warns; caller must ensure eventual flush/reset.
  - Padding math is subtle and protocol-facing.
- Study notes:
  - The “virtual subbuffer” idea is the core concept here.
  - Direct-flush fast path avoids copying when a coherent buffer arrives into an empty bucket.

## `sources/lttng-tools/src/common/consumer/metadata-bucket.hpp`
- Declares the opaque metadata bucket API used to accumulate and flush metadata subbuffers.
- Important symbols:
  - `metadata_bucket_flush_cb`
  - `metadata_bucket_status`
  - `metadata_bucket_create/destroy/fill/reset`
- Dependencies: `consumer.hpp` for `stream_subbuffer`.
- Integration role:
  - Thin interface boundary keeping bucket internals private while exposing a callback-driven flush model.
- Risks:
  - API leaves threading policy to caller; no internal synchronization.
  - Flush callback returning negative status is the only failure channel.
- Study notes:
  - Minimal header; behavior is entirely defined by `metadata_bucket_fill()` in the `.cpp`.

## `sources/lttng-tools/src/common/consumer/metadata-switch-timer-task.cpp`
- Implements the periodic metadata switch/request timer for UST metadata.
- Important symbols:
  - `metadata_switch_timer_task::_run()` checks `_channel.switch_timer_error`, then calls `lttng_ustconsumer_request_metadata(..., true, 1)`.
  - On failure, permanently sets `_channel.switch_timer_error = 1`.
- Dependencies: UST consumer metadata request path plus consumer channel state.
- Integration role:
  - Periodically asks sessiond for metadata so metadata streams can advance even without direct producer activity.
- Risks:
  - No recovery path after `switch_timer_error` is set.
  - Relies on comments in header: must not take locks also used during timer stop to avoid deadlocks.
- Study notes:
  - This is one of the simplest timer tasks; the actual protocol work is delegated to `lttng_ustconsumer_request_metadata`.

## `sources/lttng-tools/src/common/consumer/metadata-switch-timer-task.hpp`
- Declares `metadata_switch_timer_task`, a periodic task bound to one metadata channel plus sessiond metadata/error sockets.
- Important symbols/configuration:
  - Constructor stores references to `_channel`, `_sessiond_metadata_socket`, `_consumer_error_socket`.
  - Doc comment explicitly warns against taking mutexes that are also held in `consumer_timer_switch_stop()`.
- Dependencies: `consumer.hpp`, scheduler.
- Integration role:
  - Scheduling wrapper used by channel metadata flush/request machinery.
- Risks:
  - Lifetime of referenced sockets/channel must exceed task lifetime.
  - Deadlock warning in the header is a key maintenance constraint.
- Study notes:
  - The header comment is more important than the code volume; it captures a non-obvious stop-path constraint.

## `sources/lttng-tools/src/common/consumer/monitor-timer-task.cpp`
- Implements periodic channel buffer usage sampling and reporting to sessiond.
- Important symbols:
  - Local `sample_channel_positions()` snapshots each stream, computes per-stream `produced - consumed`, tracks channel `highest`/`lowest` usage, and sums `stream.output_written`.
  - `monitor_timer_task::_run()` selects backend callbacks based on `the_consumer_data.type`, fills `lttcomm_consumer_channel_monitor_msg`, and writes it atomically to `_channel_monitor_pipe`.
- Dependencies: kernel/UST snapshot APIs, consumer state, URCU iteration via `channel.get_streams()`, sessiond communication struct `lttcomm_consumer_channel_monitor_msg`.
- Integration role:
  - Periodic observability path for sessiond to track buffer pressure and consumed volume.
  - Uses `output_written` rather than consumed snapshot for total-consumed accounting.
- Risks:
  - Pipe write assumes `sizeof(msg) <= PIPE_BUF`; safe today, but future message growth would matter.
  - Sampling holds channel then stream locks and can skip deleted nodes; stats can be approximate under churn.
  - Dropped samples on `EAGAIN` are silent operationally except for debug logging.
- Study notes:
  - “Highest/lowest use” is instantaneous buffer occupancy; “consumed_since_last_sample” is derived from cumulative output bytes.
  - Backend selection mirrors the consumer’s kernel/UST split pattern.

## `sources/lttng-tools/src/common/consumer/monitor-timer-task.hpp`
- Declares `monitor_timer_task`, a periodic reporting task for one channel.
- Important symbols/configuration:
  - Constructor captures channel reference and write-only monitor pipe FD, asserting the FD is valid.
  - Task name includes channel name/key/session ID.
- Dependencies: `consumer.hpp`, scheduler.
- Integration role:
  - Stored on `lttng_consumer_channel::monitor_timer_task` and scheduled by channel monitoring setup.
- Risks:
  - Raw pipe FD is captured by value; external close/ownership changes can invalidate later writes.
- Study notes:
  - Keep in mind this task reports only; it does not modify buffer state.

## `sources/lttng-tools/src/common/consumer/pending-memory-reclamation-tracker.cpp`
- Implements a process-global tracker for user-initiated memory reclamation requests that span multiple streams.
- Important symbols:
  - Global instance `the_pending_memory_reclamation_tracker`.
  - `register_stream()` increments pending count per request token.
  - `stream_completed()` decrements count, sends completion when it reaches zero, and reschedules the channel’s reclaim timer task.
  - `complete_if_no_pending_streams()` handles the zero-stream fast path.
  - `_send_completion_notification()` builds and sends a typed consumer-error message over the error socket.
- Dependencies: consumer stream/channel structs, scheduler, error socket protocol structs, pthread lock guard, unix socket send helper.
- Integration role:
  - Synchronization layer between per-stream asynchronous reclaim completion and sessiond-visible “request complete” notifications.
  - Also resumes suspended periodic reclaim tasks after explicit reclaim commands finish.
- Risks:
  - `_scheduler` and `_error_socket` are nullable and must be initialized first.
  - Token accounting errors can lead to leaked pending entries or premature completion notifications.
  - Completion path reaches back into `stream.chan`; channel lifetime must still be valid.
- Study notes:
  - This is coordination logic, not reclamation logic.
  - The completion notification rides the same error socket channel used for other consumer->sessiond control/error messages.

## `sources/lttng-tools/src/common/consumer/pending-memory-reclamation-tracker.hpp`
- Declares the tracker class for pending multi-stream memory reclamation operations.
- Important symbols/configuration:
  - Internal `_pending_stream_counts` map from request token to outstanding stream count.
  - Setters for `_error_socket` and `_scheduler`.
  - Public methods: `register_stream`, `stream_completed`, `complete_if_no_pending_streams`.
- Dependencies: scheduler, optional forward declarations, mutex/unordered_map.
- Integration role:
  - Shared coordination utility used by reclaim-related consumer code.
- Risks:
  - Class guarantees are purely runtime/documentation-based; misuse before `set_error_socket()`/`set_scheduler()` will fail late.
- Study notes:
  - Header docs clearly describe the intended lifecycle of explicit reclaim requests.

## `sources/lttng-tools/src/common/consumer/reclaim.hpp`
- Defines the tiny result struct returned by memory reclamation operations.
- Important symbols:
  - `lttng::consumer::memory_reclaim_result` with `subbuffers_reclaimed` and `pending_subbuffers_to_reclaim`.
- Dependencies: only `<cstdint>`.
- Integration role:
  - Shared value type used by reclaim code and timer tasks to report immediate vs deferred reclaim progress.
- Risks:
  - No semantic metadata beyond field names; callers must interpret counts consistently.
- Study notes:
  - This is intentionally minimal and ABI-friendly.

## `sources/lttng-tools/src/common/consumer/watchdog-timer-task.cpp`
- Implements the buffer-stall watchdog task for UST channels and sessiond notification of reclaimed owner IDs.
- Important symbols:
  - `notify_sessiond_about_reclaimed_owner_ids()` serializes a header, fixed payload, and vector of `uint32_t` owner IDs over the error socket.
  - `stall_watchdog_timer()` calls `lttng_ustconsumer_fixup_stalled_channel()` and sends owner-reclaim notifications on success.
  - `watchdog_timer_task::_run()` and `watchdog_timer_task::run()` wrap the helper; `run()` can also un-boost the period once no owners are observed.
- Dependencies: UST consumer fixup logic, protected socket, scheduler base class, set/vector serialization helpers.
- Integration role:
  - Operational recovery mechanism for stalled channel owners plus a feedback path to sessiond.
  - `run()` supports synchronous/manual execution in addition to periodic scheduling.
- Risks:
  - Multi-part socket send is not transactional; truncation/errors after header send can leave peer-side framing issues unless protocol handles it robustly.
  - Assumes non-metadata channels and a valid error socket.
  - Boost/unboost state is guarded in `run()` but not in `_run()`, so scheduling behavior depends on caller path.
- Study notes:
  - This file is protocol-heavy: most of the code is notification framing rather than stall detection itself.
  - The distinction between periodic `_run()` and explicit `run()` matters.

## `sources/lttng-tools/src/common/consumer/watchdog-timer-task.hpp`
- Declares `watchdog_timer_task`, a periodic task for stalled-buffer remediation.
- Important symbols/configuration:
  - Constructor stores channel reference, error socket reference, and original period.
  - `boost_period()` temporarily shortens the task period and marks `_is_boosted`.
  - `run()` performs a guarded synchronous watchdog pass.
- Dependencies: `consumer.hpp`, scheduler, `std::atomic`.
- Integration role:
  - Stored in `lttng_consumer_channel::stall_watchdog_timer_task`; supports both scheduled and ad hoc triggering.
- Risks:
  - Header declares adaptive period behavior, but coordination with external scheduler timing is implicit.
  - Reference lifetime requirements are the same as other timer tasks.
- Study notes:
  - Pair with the `.cpp` to see how boosted periods are reset only when `observed_count == 0`.

## `sources/lttng-tools/src/common/container-wrapper.hpp`
- Generic C++ utility layer that wraps C-style containers/ranges with STL-like iteration.
- Important symbols:
  - `random_access_container_wrapper<...>`: exposes `begin/end/size/operator[]` over a foreign container using a `ContainerOperations` policy.
  - Nested `_iterator` provides random-access-ish iteration over indexes.
  - `dereferenced_mapped_values_view<ContainerType, ElementType>` exposes dereferenced `.second` values from associative containers of owning pointers.
- Dependencies: exception/format helpers, iterator/type traits, macros.
- Integration role:
  - Infrastructure for bridging C container APIs or pointer-owning maps into idiomatic range-based C++ loops elsewhere in the codebase.
- Risks:
  - `_iterator` inherits from deprecated `std::iterator`.
  - Bounds checking only occurs in `operator[]`; iterator dereference assumes valid index.
  - `const_cast` in mutable `operator[]` is intentional but easy to misread.
- Study notes:
  - `ContainerOperations` is the key abstraction point for the random-access wrapper.
  - `dereferenced_mapped_values_view` is simpler and likely lower-risk.

## `sources/lttng-tools/src/common/context.cpp`
- Implements parsing of application context strings of the form `"$app.provider:context"`.
- Important symbols:
  - `parse_application_context()` validates prefix, finds `:`, allocates/copies provider and context name substrings, and returns them through out-parameters.
- Dependencies: local header, logging/macros, C string/memory routines.
- Integration role:
  - Small parser utility for context specification handling.
- Risks:
  - Uses manual allocation/copying and has several boundary conditions; callers must free outputs only on success.
  - Provider extraction intentionally includes the leading `.` by copying from `sizeof(app_ctx_prefix) - 1`; worth verifying against expected consumer format.
- Study notes:
  - Read together with the header comment to confirm whether returned provider names are intended to include the dot separator.

## `sources/lttng-tools/src/common/context.hpp`
- Declares the application-context parser utility.
- Important symbols:
  - `parse_application_context(const char *str, char **provider_name, char **ctx_name)`.
- Dependencies: only common macros.
- Integration role:
  - Public declaration for parsing `$app.*` context strings in command/config handling code.
- Risks:
  - Ownership contract is manual and must be followed by callers.
- Study notes:
  - Header comment is the main contract; implementation details are in `context.cpp`.

## `sources/lttng-tools/src/common/credentials.cpp`
- Implements optional UID/GID accessors and equality helpers for `lttng_credentials`.
- Important symbols:
  - `lttng_credentials_get_uid/gid()`
  - `lttng_credentials_is_equal_uid/gid()`
  - `lttng_credentials_is_equal()`
- Dependencies: `credentials.hpp`, optional macros, assertions.
- Integration role:
  - Small value-utility layer used by code that needs to compare or extract partially-specified credentials.
- Risks:
  - Getter functions assume the optional fields are set and use `LTTNG_OPTIONAL_GET`; callers must respect that precondition.
- Study notes:
  - Equality helpers explicitly treat “both unset” as equal.

## `sources/lttng-tools/src/common/credentials.hpp`
- Declares the credentials value type and its helpers.
- Important symbols:
  - `struct lttng_credentials` with optional `uid` and `gid`.
  - Getter and equality function declarations.
- Dependencies: macros, optional support, `<sys/types.h>`.
- Integration role:
  - Lightweight shared representation of user/group credentials across the codebase.
- Risks:
  - Optional fields make caller-side validation necessary before raw access.
- Study notes:
  - Minimal header; behavior is unsurprising aside from the optional-field contract.

## `sources/lttng-tools/src/common/ctl/domain.cpp`
- Implements conversion from internal `lttng::domain_class` to public `lttng_domain_type`.
- Important symbols:
  - `lttng::ctl::get_lttng_domain_type_from_domain_class()`
  - Covers kernel, UST, JUL, Python logging, Log4j, and Log4j2.
- Dependencies: public `lttng/domain.h`, internal `common/ctl/domain.hpp`, exception helpers.
- Integration role:
  - Translation shim between modern internal typed domain representation and legacy/public control API enum.
- Risks:
  - Default branch throws invalid-argument for unsupported future enum values; callers must be exception-safe.
  - Exception message text says conversion is from `lttng_domain_type enum` to `lttng::domain_class`, which appears reversed.
- Study notes:
  - Small but protocol-facing utility; enum coverage must track any future `domain_class` expansion.

## `sources/lttng-tools/src/common/ctl/domain.hpp`
- Declares the domain-class to `lttng_domain_type` conversion helper.
- Important symbols:
  - `lttng::ctl::get_lttng_domain_type_from_domain_class(lttng::domain_class)`
- Dependencies: `common/domain.hpp`, public `lttng/lttng.h`.
- Integration role:
  - Header-level bridge between internal control abstractions and public C API enums.
- Risks:
  - Any new domain class requires corresponding implementation updates to avoid runtime exceptions.
- Study notes:
  - Pure declaration; all behavior is in `domain.cpp`.
