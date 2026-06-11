## `sources/lttng-tools/src/common/config/session-config.cpp`
- Purpose: implements XML session config serialization helpers and the full XML-to-runtime loader for LTTng sessions, domains, channels, events, contexts, trackers, snapshot outputs, and rotation schedules.
- Important symbols/configuration: a large set of `config_element_*` / `config_*` string constants define the XML vocabulary; `encoded_string` wraps `xmlBuffer` ownership for UTF-8-safe writes; `session_config_validation_ctx` owns libxml schema parser/validator state; `config_writer_*` exposes a small XML writer API; `config_load_session()` is the public entry point.
- Dependencies: heavy use of libxml2 (`xmlTextWriter`, schema validation, DOM traversal), LTTng control APIs (`lttng_create_session_ext`, `lttng_enable_channel`, `lttng_enable_event_with_exclusions`, tracker/session descriptor/snapshot/rotation APIs), and internal helpers like `lttng_dynamic_buffer`, `lttng_secure_getenv`, `utils_get_home_dir`, `utils_get_rundir`.
- Integration role: this is the bridge between persisted `.lttng` XML files and live session daemon state. It validates configs against the XSD, creates/destroys sessions, applies overrides, then materializes channels/events/contexts/trackers in dependency order.
- Risks: parsing is long and schema-driven, so maintenance cost is high when XML vocabulary evolves; `process_channel_attr_node()` treats any non-recognized trailing child as `contexts`, relying on XSD to reject unexpected nodes; `load_session_from_path()` autoload system-path branch formats `path_buf` but, on success, assigns `path_ptr = sys_path.get()` instead of `path_buf`, which looks like a real path-selection bug; the `__cpluslus` typo means the `extern "C"` guard is ineffective in C++ builds.
- Study notes: follow the control flow `config_load_session()` -> `load_session_from_path()` -> `load_session_from_file()` -> `process_session_node()` -> `process_domain_node()`; the code clearly separates creation-time event enabling from final enable/disable state reconciliation (`CREATION` vs `ENABLE`).

## `sources/lttng-tools/src/common/config/session-config.hpp`
- Purpose: declares the public config loader entry point and the XML writer helper API used to emit session configuration files.
- Important symbols/configuration: `config_load_session_override_attr` carries output/session-name overrides; `struct config_writer` is opaque; `config_load_session()` documents default search order (`$HOME/.lttng/sessions`, then `/etc/lttng/sessions` via configured macros).
- Dependencies: includes the session ABI header and common macros; intentionally keeps implementation details out of the interface.
- Integration role: this is the stable boundary other components call to load session XML or serialize it without depending on libxml internals.
- Risks: override fields are raw mutable `char *` pointers with no ownership semantics documented here; consumers must know lifetime rules from usage, not from type design.
- Study notes: pair with `session-config.cpp`; the header is small, but the doc comments capture expected loader behavior and search precedence.

## `sources/lttng-tools/src/common/consumer/consumer-channel.cpp`
- Purpose: implements `lttng::consumer::stream_set`, an iterable view over a channel’s streams spanning two storage domains: published streams in the global hash table and unpublished streams still on the per-channel list.
- Important symbols/configuration: `stream_set::filter` limits iteration to `PUBLISHED` or `UNPUBLISHED`; iterator state is split by `_phase_t`; `operator*()` maps either hash-table nodes or list nodes back to `lttng_consumer_stream`.
- Dependencies: uses global `the_consumer_data.stream_per_chan_id_ht`, liburcu list primitives, and `container_of` helpers from internal utilities.
- Integration role: gives channel code a unified forward-iterator abstraction without forcing callers to understand whether a stream is already published globally or still pending on the channel list.
- Risks: correctness depends on caller-held locks plus the internal RCU read lock from `stream_set`; invalid use outside the documented locking discipline could race with stream publication/deletion.
- Study notes: start at `lttng_consumer_channel::get_streams()`; the two-phase iterator is the key idea, not the wrapper itself.

## `sources/lttng-tools/src/common/consumer/consumer-channel.hpp`
- Purpose: declares the `stream_set` iterable abstraction returned by channels for enumerating streams safely under RCU.
- Important symbols/configuration: `stream_set` owns an `lttng::urcu::scoped_rcu_read_lock`; iterator carries a union of hash-table iteration state and unpublished-list state; `filter` is optional and defaults to “all”.
- Dependencies: `<common/urcu.hpp>`, vendor `optional`, and forward declarations of `lttng_consumer_channel` / `lttng_consumer_stream`.
- Integration role: provides a C++-style range interface over the existing C data structures used by the consumer daemon.
- Risks: iterator inherits from `std::iterator`, which is deprecated in modern C++; any future toolchain cleanup will likely need a traits rewrite.
- Study notes: the header explains the iterator’s lifetime model better than the `.cpp`: the `stream_set` object itself keeps the RCU read-side critical section active for the whole iteration.

## `sources/lttng-tools/src/common/consumer/consumer-metadata-cache.cpp`
- Purpose: manages an in-memory metadata cache for consumer channels, including versioned writes, reset-on-regeneration behavior, allocation/destruction, and waiting for cache contents to be flushed to the metadata stream.
- Important symbols/configuration: `metadata_cache_update_version()` distinguishes same/new/older versions; `consumer_metadata_cache_write()` returns `APPENDED_CONTENT`, `INVALIDATED`, or `NO_CHANGE`; `consumer_wait_metadata_cache_flushed()` blocks on `metadata_consumed_wait_queue`.
- Dependencies: relies on `lttng_dynamic_buffer`, channel/stream locks, `DEFAULT_METADATA_CACHE_SIZE`, and UST/kernel metadata consumption state exposed through `lttng_consumer_channel` / `lttng_consumer_stream`.
- Integration role: decouples metadata acquisition from metadata stream consumption so sessiond/consumer synchronization can tolerate fragmented or overlapping metadata updates while preserving version boundaries.
- Risks: write semantics assume overlapping writes are logically identical; there is no content verification on overwrite paths, so silent inconsistencies would not be detected here.
- Study notes: the lock ordering is explicit in comments: metadata cache lock nests inside consumer/channel state; understand `consumer_metadata_cache_is_flushed()` before reasoning about metadata wait behavior.

## `sources/lttng-tools/src/common/consumer/consumer-metadata-cache.hpp`
- Purpose: declares the metadata cache data structure and the small API for writing, allocating, destroying, and waiting on metadata flush completion.
- Important symbols/configuration: `consumer_metadata_cache` stores `version`, contiguous `contents`, and a `pthread_mutex_t lock`; `consumer_metadata_cache_write_status` describes caller-visible cache state transitions.
- Dependencies: depends on `consumer.hpp` for channel/stream types and `dynamic-buffer.hpp` for storage.
- Integration role: this header exposes the cache contract used by UST metadata synchronization and channel teardown paths.
- Risks: concurrency guarantees are comment-only; callers must obey locking discipline manually.
- Study notes: the enum documentation is useful because the cache API is semantic, not just read/write bytes.

## `sources/lttng-tools/src/common/consumer/consumer-stream.cpp`
- Purpose: central implementation of consumer stream lifecycle and subbuffer processing: stream creation/destruction, mmap/splice consumption, metadata synchronization, index emission, output rotation, metadata version handling, live-beacon behavior, and memory reclamation hooks.
- Important symbols/configuration: `consumer_stream_create()` wires per-stream callbacks into `read_subbuffer_ops`; metadata streams use different lock/consume/pre/post-consume paths than data streams; `consumer_stream_open_packet()` and `post_consume_open_new_packet()` handle rotation-time packet opening; `consumer_stream_metadata_set_version()` resets bucketized metadata state.
- Dependencies: large cross-cutting dependency surface: kernel ctl, UST consumer, relayd, index writing, trace chunks, metadata bucketization, URCU hash tables/lists, and the global `the_consumer_data.type`.
- Integration role: this is the execution core of the consumer side data path. It translates tracer subbuffers into disk/network output, keeps per-stream/channel statistics updated, coordinates metadata/data ordering, and owns stream teardown semantics.
- Risks: very lock-sensitive; stream/channel/global locks plus metadata rendezvous locks are mixed throughout. One visible logic risk is in `post_consume_check_metadata_rotate_ready()`: in the fallback path for tracers without the metadata coherency indicator, produced/consumed snapshots are read but never compared, so `is_metadata_coherent` may remain false unless `snapshot_ret == -ENODATA/-EAGAIN`; this looks incomplete. Another risk is the many behavior branches by consumer type/output/metadata flag, which makes regression coverage important.
- Study notes: read in slices, not top-to-bottom: (1) subbuffer consume path, (2) metadata sync/versioning, (3) stream lifecycle, (4) output/index rotation. The callback array assembled in `consumer_stream_create()` is the best map of runtime behavior.

## `sources/lttng-tools/src/common/consumer/consumer-stream.hpp`
- Purpose: declares the public stream-management API used by the consumer subsystem.
- Important symbols/configuration: creation/destruction functions, output/index helpers, metadata helpers, `consumer_stream_open_packet_status`, and reclamation APIs returning `lttng::consumer::memory_reclaim_result`.
- Dependencies: includes `consumer.hpp` and reclaim interfaces; most types are defined elsewhere.
- Integration role: this is the operational surface for stream objects across timer tasks, channel management, and tracer backends.
- Risks: several functions depend on strict lock preconditions documented only in comments; misuse would compile cleanly.
- Study notes: the comments are worth keeping aligned with implementation because many functions are fundamentally concurrency contracts.

## `sources/lttng-tools/src/common/consumer/consumer-testpoint.hpp`
- Purpose: declares internal consumer-daemon testpoints for thread-level fault injection or test instrumentation.
- Important symbols/configuration: `TESTPOINT_DECL(...)` for `consumerd_thread_channel`, `consumerd_thread_metadata`, `consumerd_thread_data`, `consumerd_thread_data_poll`, and `consumerd_thread_sessiond`.
- Dependencies: only `common/testpoint/testpoint.hpp`.
- Integration role: provides named hooks for tests around major consumer threads without polluting production control flow in this header.
- Risks: none visible in this file beyond testpoint misuse elsewhere.
- Study notes: useful breadcrumb when reading code paths that gate behavior on testpoints.

## `sources/lttng-tools/src/common/consumer/consumer-timer.cpp`
- Purpose: starts/stops scheduler-backed periodic tasks for metadata switching, live mode, channel monitoring, stall watchdogs, and memory reclamation.
- Important symbols/configuration: `is_userspace_consumer()` gates metadata switching to UST consumers; each `consumer_timer_*_start` allocates a specific task object and schedules it; `the_channel_monitor_pipe` is a process-global atomic FD used by monitor timer tasks.
- Dependencies: depends on concrete timer task classes (`live_timer_task`, `memory_reclaim_timer_task`, `metadata_switch_timer_task`, `monitor_timer_task`, `watchdog_timer_task`), `protected_socket`, the scheduler, and global consumer type/state.
- Integration role: this file is the thin orchestration layer between channel configuration and the asynchronous scheduler infrastructure that executes recurring maintenance work.
- Risks: stop functions assume the corresponding task pointer is non-null in some cases (`consumer_timer_switch_stop`, `consumer_timer_monitor_stop`, `consumer_timer_stall_watchdog_stop`, `consumer_timer_memory_reclaim_stop`); callers must enforce lifecycle correctness. Memory reclaim period is derived heuristically as `max(max_age/2, DEFAULT_MINIMAL_MEMORY_RECLAIM_TIMER_PERIOD_MS)`, so tuning lives here.
- Study notes: the implementation is intentionally small because task logic lives in dedicated task classes; this file mostly captures creation conditions and scheduling cadence.

## `sources/lttng-tools/src/common/consumer/consumer-timer.hpp`
- Purpose: declares the consumer timer control functions and exposes the channel-monitor pipe accessor/mutator.
- Important symbols/configuration: start/stop pairs for switch/live/monitor/watchdog/memory-reclaim timers, all parameterized by channel plus scheduler and, where needed, sockets.
- Dependencies: includes `consumer.hpp` and the scheduler API.
- Integration role: this is the public timer-management surface used by consumer channel/session lifecycle code.
- Risks: lock/lifecycle expectations are not restated here, so callers need implementation knowledge or external conventions.
- Study notes: pair with `consumer-timer.cpp`; the signatures make the task dependencies visible even though the task classes are elsewhere.

## `sources/lttng-tools/src/common/consumer/consumer-type.hpp`
- Purpose: defines the consumer-type enum and a `fmt` formatter specialization for readable logging.
- Important symbols/configuration: `enum lttng_consumer_type` includes `UNKNOWN`, `KERNEL`, `64_UST`, and `32_UST`; `fmt::formatter<lttng_consumer_type>` maps enum values to human-readable strings.
- Dependencies: `<common/format.hpp>` and `fmt`; includes a comment about an old GCC bug requiring the specialization to live in namespace `fmt`.
- Integration role: standardizes how consumer type is represented in typed code and in formatted diagnostics.
- Risks: `default: std::abort()` makes unknown enum values fail hard rather than degrade gracefully, which is intentional but strict.
- Study notes: tiny file, but it is an example of the codebase’s pattern of attaching `fmt` formatters close to type definitions.
