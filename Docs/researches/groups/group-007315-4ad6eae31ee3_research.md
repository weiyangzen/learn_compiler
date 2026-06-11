## `sources/lttng-tools/src/bin/lttng-relayd/main.cpp`
- Purpose: primary relay daemon entrypoint and protocol engine. It parses config/env/CLI, initializes global registries and threads, accepts control/data sockets, and dispatches relay protocol commands for sessions, streams, indexes, trace chunks, and viewer/live integration.
- Important symbols/config:
  - Global options: `opt_output_path`, `opt_working_directory`, `opt_pid_file`, `opt_group_output_by`, `opt_allow_clear`, `opt_dynamic_port_allocation`, `lttng_opt_fd_pool_size`.
  - Global registries: `relay_streams_ht`, `viewer_streams_ht`, `sessions_ht`, `viewer_sessions_ht`, `sessiond_trace_chunk_registry`, `the_fd_tracker`, `health_relayd`.
  - Thread state: `listener_thread`, `dispatcher_thread`, `worker_thread`, `health_thread`, `relay_conn_queue`, `relay_conn_pipe`, `dispatch_thread_exit`, `lttng_relay_ready`.
  - CLI/config handling centers on `long_options`, `set_option()`, `config_entry_handler()`, `set_options()`, and `set_fd_pool_size()`.
- Dependencies:
  - Internal relay modules: `connection`, `session`, `stream`, `ctf-trace`, `index`, `live`, `viewer-session`, `viewer-stream`, `sessiond-trace-chunks`, `tcp_keep_alive`, `tracefile-array`, `utils`.
  - Common infra: URI/socket abstractions, fd tracker, health, systemd notify, dynamic buffers, config parser, URCU, futex queueing, trace chunk/sessiond comm ABIs.
- Integration role:
  - `relay_thread_listener()` owns listening sockets, creates `relay_connection` objects, and feeds the dispatcher queue.
  - `relay_thread_dispatcher()` bridges accepted connections to the worker thread via `relay_conn_pipe`.
  - `relay_thread_worker()` multiplexes control and data connections; control is deliberately prioritized over data.
  - Control command handlers (`relay_create_session`, `relay_add_stream`, `relay_recv_index`, `relay_create_trace_chunk`, `relay_close_trace_chunk`, etc.) are the protocol boundary between producer daemons and storage/viewer state.
- Risks:
  - Heavy use of globals and cross-thread ownership makes lifetime bugs easy, especially around session/stream abort, RCU teardown, and trace chunk transitions.
  - Protocol compatibility logic is version-fragmented (`2.1`, `2.4`, `2.11`, `2.15+`) and sensitive to struct packing/endian correctness.
  - `publish_connection_local_streams()` manually unlocks `session->lock` after an RAII guard is created; that pattern is worth auditing closely.
  - Error paths often stop all threads; localized failures can escalate to daemon-wide shutdown.
- Study notes:
  - Start from `main()`, then `relay_thread_listener()`, `relay_thread_dispatcher()`, `relay_thread_worker()`.
  - For protocol understanding, follow `relay_process_control_command()` and the control/data state machines (`relay_process_control_receive_*`, `relay_process_data_receive_*`).
  - Trace chunk rotation flow is split across create/rotate/close handlers here and stream/session helpers elsewhere.

## `sources/lttng-tools/src/bin/lttng-relayd/session.cpp`
- Purpose: implements relay session creation, lookup, output path initialization, trace chunk association, teardown, and rotation-state coordination across sessions.
- Important symbols/config:
  - Session ids are allocated from `last_relay_session_id` under `last_relay_session_id_lock`.
  - Output path generation depends on `opt_group_output_by` via `init_session_output_path_group_by_host()` and `init_session_output_path_group_by_session()`.
  - `session_create_output_directory_handle()` and `session_set_anonymous_chunk()` bridge session metadata to on-disk ownership.
  - `is_name_path_safe()` rejects empty, hidden, or path-separator-containing names.
- Dependencies:
  - Uses `sessiond_trace_chunk_registry` for per-sessiond chunk sharing.
  - Uses `ctf_trace` and `stream` lifetimes indirectly through `session_close()`.
  - Uses fd-tracked directory handles and trace chunk APIs for filesystem ownership.
- Integration role:
  - `session_create()` is called from `RELAYD_CREATE_SESSION` handling and decides whether the session uses an existing chunk, an anonymous chunk, or a plain output directory.
  - `session_has_ongoing_rotation()` lets other components check rotation state across multiple relay sessions belonging to the same session daemon session.
  - `session_close()` closes traces and unpublished streams, then releases the self-reference created at session creation.
- Risks:
  - Session lifetime is RCU/refcount-driven; callers must respect `session_get()/session_put()`.
  - `base_path` validation only explicitly rejects `"../"`; other normalization edge cases depend on upstream invariants.
  - Rotation logic spans multiple sessions sharing `sessiond_uuid` and `id_sessiond`; wrong grouping would affect chunk rename coordination.
- Study notes:
  - Read `session_create()` carefully; it contains the protocol-era split between pre-2.11 anonymous chunk behavior and 2.11+ trace-chunk behavior.
  - The self-reference release in `session_close()` is a key ownership convention.

## `sources/lttng-tools/src/bin/lttng-relayd/session.hpp`
- Purpose: declares `relay_session` and its public lifecycle/query functions.
- Important symbols/config:
  - Identity: relay-local `id`, optional producer `id_sessiond`, `sessiond_uuid`, optional `creation_time`.
  - Output/routing: `session_name`, `hostname`, `base_path`, `output_path`, `output_directory`.
  - Concurrency/lifecycle: `urcu_ref ref`, `lock`, `recv_list_lock`, `session_n`, `rcu_node`.
  - Rotation/chunk fields: `current_trace_chunk`, `pending_closure_trace_chunk`, `ongoing_rotation`, `has_rotated`.
  - Viewer interaction: `viewer_attached`, `viewer_session_node`, `new_streams`.
- Dependencies:
  - Pulls in optional/UUID/trace chunk APIs and hashtable/URCU types.
- Integration role:
  - Central shared state object referenced by traces, streams, and viewer sessions.
  - Header documents several protocol distinctions, especially output path semantics for peers `< 2.11`.
- Risks:
  - Many booleans encode protocol and lifecycle state; valid state combinations are not self-enforcing.
  - Locking rules are implied by comments rather than typed abstractions.
- Study notes:
  - Use the field comments as the best compact map of relay session semantics before reading implementation.

## `sources/lttng-tools/src/bin/lttng-relayd/sessiond-trace-chunks.cpp`
- Purpose: maintains a relay-local registry of per-sessiond trace chunk registries keyed by `sessiond_uuid`, enabling chunk sharing across multiple relay sessions from the same session daemon.
- Important symbols/config:
  - `sessiond_trace_chunk_registry` owns a `cds_lfht`.
  - `trace_chunk_registry_ht_element` holds key, refcount, RCU node, and embedded `lttng_trace_chunk_registry *`.
  - Main APIs: `session_created`, `session_destroyed`, `publish_chunk`, `get_chunk`, `get_anonymous_chunk`, `chunk_exists`.
- Dependencies:
  - Uses `lttng_trace_chunk_registry_*` APIs heavily.
  - Depends on URCU hash tables/refcounting for concurrent lookup and deferred free.
- Integration role:
  - Sessions notify create/destroy so the relay can retain one chunk registry per originating session daemon.
  - `publish_chunk()` de-duplicates chunks by `(sessiond_uuid, session_id, chunk_id)` and intentionally drops the registry’s own retained reference so relay/session/stream ownership controls chunk lifetime.
- Risks:
  - Registry reference accounting is subtle: session creation acquires/creates, session destruction releases twice on successful `find()` (session-held ref + lookup-acquired ref).
  - Destruction assumes the registry object is created/destroyed by the same thread.
  - Chunk deduplication correctness is critical for multi-domain rotations sharing a directory handle.
- Study notes:
  - The large header comment is accurate and worth treating as the design contract.
  - `sessiond_trace_chunk_registry_publish_chunk()` explains the unusual reference-dropping policy that differs from consumerd.

## `sources/lttng-tools/src/bin/lttng-relayd/sessiond-trace-chunks.hpp`
- Purpose: public API for the relay’s per-sessiond trace chunk registry layer.
- Important symbols/config:
  - Opaque `sessiond_trace_chunk_registry`.
  - Exposes lifecycle and lookup/publish operations for chunks and anonymous chunks.
- Dependencies:
  - Thin declaration layer over `common/trace-chunk.hpp` and `common/uuid.hpp`.
- Integration role:
  - Used by session creation/teardown and trace chunk protocol handlers.
- Risks:
  - The interface does not encode ownership semantics; callers must know when returned chunks are referenced.
- Study notes:
  - Pair with the `.cpp` file; the interesting behavior is in lifetime/refcount policy, not the declarations.

## `sources/lttng-tools/src/bin/lttng-relayd/stream.cpp`
- Purpose: implements relay stream lifecycle, file/index output, packet writes, tracefile rotation, session rotation, publication, and close behavior.
- Important symbols/config:
  - `stream_create()` initializes file output from the session’s current trace chunk, allocates `indexes_ht`, and inserts the stream into both session recv list and global stream hash.
  - Rotation helpers: `stream_complete_rotation()`, `stream_rotate_data_file()`, `rotate_truncate_stream()`, `try_rotate_stream_data()`, `try_rotate_stream_index()`, `stream_set_pending_rotation()`.
  - Write/index path: `stream_init_packet()`, `stream_write()`, `stream_update_index()`, `stream_complete_packet()`, `stream_add_index()`.
  - Teardown/publication: `stream_publish()`, `try_stream_close()`, `stream_release()`.
- Dependencies:
  - `relay_index_*` APIs for control/data-side index correlation.
  - `tracefile_array` for reader/writer head tracking under file rotation.
  - `lttng_trace_chunk` and `fs_handle` for chunk-scoped filesystem operations.
  - Session and trace objects for ownership and visibility.
- Integration role:
  - Data thread writes packet payloads here.
  - Control thread writes index metadata here.
  - Rotation commands set pending rotation here; viewer behavior relies on fields like `completed_rotation_count` and `last_rotation_was_to_null_chunk`.
- Risks:
  - Control/data reordering is explicitly handled but fragile; `rotate_truncate_stream()` exists because rotation commands can arrive after excess data is already written.
  - `stream_release()` unconditionally calls `stream_complete_rotation()`; if `ongoing_rotation` were unset at final release this relies on assumptions about state.
  - Close semantics depend on `last_net_seq_num`, `prev_data_seq`, partial index cleanup, and session abort flags; protocol deviations can leak or prematurely destroy streams.
- Study notes:
  - The stream file/index rotation interplay is the core complexity here.
  - Distinguish three rotation concepts: tracefile size rotation, session trace chunk rotation, and viewer catch-up behavior.

## `sources/lttng-tools/src/bin/lttng-relayd/stream.hpp`
- Purpose: declares `relay_stream`, per-stream rotation metadata, and public stream operations.
- Important symbols/config:
  - Core progress markers: `prev_data_seq`, `prev_index_seq`, `last_net_seq_num`, `tracefile_size_current`, `pos_after_last_complete_data_index`, `index_received_seqcount`.
  - Rotation state: optional `ongoing_rotation`, `completed_rotation_count`, `last_rotation_was_to_null_chunk`.
  - Storage handles: `file`, `index_file`, `trace_chunk`, `tfa`.
  - Visibility/lists: `stream_node`, `recv_node`, `published`, `in_stream_ht`.
- Dependencies:
  - References `session.hpp`, `tracefile-array.hpp`, buffer views, trace chunks, hashtable types.
- Integration role:
  - Shared state touched by control, data, session, and viewer code.
  - Comments clarify why a stream may temporarily have no current trace chunk.
- Risks:
  - Header exposes many mutable fields directly; invariants rely on lock discipline and conventions.
- Study notes:
  - Read this before `stream.cpp`; the field comments explain why the implementation tracks both index and data progress independently.

## `sources/lttng-tools/src/bin/lttng-relayd/tcp_keep_alive.cpp`
- Purpose: parses relayd TCP keep-alive environment variables, detects platform support, normalizes per-platform values, and applies socket options to accepted sockets.
- Important symbols/config:
  - Global constructor-initialized state: `the_support`, `the_config`.
  - Parsing helpers: `get_env_int()`, `convert_idle_time()`, `convert_abort_threshold()`, `tcp_keep_alive_init_config()`.
  - Runtime entrypoint: `socket_apply_keep_alive_config(int socket_fd)`.
  - Env vars come from `DEFAULT_LTTNG_RELAYD_TCP_KEEP_ALIVE_*`.
- Dependencies:
  - Common secure getenv, config boolean parsing, time constants, system socket/TCP option APIs.
- Integration role:
  - Listener thread applies this to every accepted relay connection before handing it to worker threads.
  - Platform abstraction covers Linux and Solaris; unsupported platforms degrade to no-op with warnings.
- Risks:
  - Constructor-based global init means configuration is fixed very early.
  - There is a suspicious parser bug: abort-threshold parsing uses `DEFAULT_LTTNG_RELAYD_TCP_KEEP_ALIVE_MAX_PROBE_COUNT_ENV` in `get_env_int()` instead of the abort-threshold env name.
  - `setsockopt(... abort threshold ...)` uses `sizeof(the_config.max_probe_count)` instead of the abort-threshold field size; same size in practice for `int`, but semantically sloppy.
- Study notes:
  - Good file to review for config correctness rather than concurrency.
  - Solaris branches contain extra bounds/unit conversion rules.

## `sources/lttng-tools/src/bin/lttng-relayd/tcp_keep_alive.hpp`
- Purpose: declares the socket keep-alive application helper.
- Important symbols/config:
  - `int socket_apply_keep_alive_config(int socket_fd);`
- Dependencies:
  - Minimal header; implementation owns platform/config logic.
- Integration role:
  - Called from connection acceptance flow in `main.cpp`.
- Risks:
  - API surface is simple, but behavior depends on constructor-initialized globals in the `.cpp`.
- Study notes:
  - No hidden state here; all interesting behavior is in the implementation.

## `sources/lttng-tools/src/bin/lttng-relayd/testpoint.hpp`
- Purpose: declares internal testpoints for relay and live thread fault-injection/instrumentation.
- Important symbols/config:
  - `TESTPOINT_DECL(...)` for dispatcher, worker, listener, and live-thread variants.
- Dependencies:
  - `common/testpoint/testpoint.hpp`.
- Integration role:
  - Thread startup functions in `main.cpp` consult these hooks to force test failures.
- Risks:
  - None in normal runtime; they matter for deterministic failure-path coverage.
- Study notes:
  - Useful when tracing why thread startup code contains early `testpoint(...)` exits.

## `sources/lttng-tools/src/bin/lttng-relayd/thread-utils.cpp`
- Purpose: provides shared thread shutdown plumbing around a global quit pipe and poll-set creation.
- Important symbols/config:
  - `thread_quit_pipe[2]`.
  - APIs: `relayd_init_thread_quit_pipe()`, `relayd_notify_thread_quit_pipe()`, `relayd_close_thread_quit_pipe()`, `relayd_is_thread_quit_pipe()`, `create_named_thread_poll_set()`.
- Dependencies:
  - fd tracker pipe/poll helpers, `lttng_write`, relay globals.
- Integration role:
  - Listener and worker poll sets always include the quit pipe, giving a common cancellation mechanism.
  - `lttng_relay_stop_threads()` in `main.cpp` relies on this for coordinated shutdown.
- Risks:
  - Single global quit pipe means failure or accidental reuse affects all threads.
- Study notes:
  - Small but central utility; understanding it makes the thread loops easier to follow.

## `sources/lttng-tools/src/bin/lttng-relayd/tracefile-array.cpp`
- Purpose: tracks per-stream on-disk tracefile ring-buffer position and the sequence-number ranges stored in each file.
- Important symbols/config:
  - `tracefile_array_create/destroy/reset`.
  - `tracefile_array_file_rotate()` distinguishes read-head vs write-head movement.
  - `tracefile_array_commit_seq()` updates global and per-file seq ranges.
  - Query helpers expose head/tail file indexes and seq ranges plus `tracefile_array_seq_in_file()`.
- Dependencies:
  - Only common alloc/assert helpers.
- Integration role:
  - Stream/index code uses this to avoid exposing index files before they exist and to understand which sequence ranges survive overwrite rotation.
- Risks:
  - Logic assumes callers commit/read rotations in the right order; misuse would desynchronize data/index visibility.
- Study notes:
  - This is a compact state machine for tracefile overwrite mode. Read with `stream_update_index()` and `stream_init_packet()`.

## `sources/lttng-tools/src/bin/lttng-relayd/tracefile-array.hpp`
- Purpose: declares the tracefile ring-buffer metadata structure and helpers.
- Important symbols/config:
  - `tracefile` stores inclusive `seq_head/seq_tail`.
  - `tracefile_array` stores `file_head_read`, `file_head_write`, `file_tail`, plus overall `seq_head/seq_tail`.
  - `enum tracefile_rotate_type` differentiates read vs write rotation.
- Dependencies:
  - Plain C types only.
- Integration role:
  - Shared helper structure used by stream/index logic.
- Risks:
  - Header comment is the key invariant: viewer should only trust the read head, not the write head.
- Study notes:
  - The distinction between `file_head_read` and `file_head_write` explains many downstream checks.

## `sources/lttng-tools/src/bin/lttng-relayd/utils.cpp`
- Purpose: relayd-specific filesystem path helpers for output directory selection and LTTng rundir creation with ownership/permissions.
- Important symbols/config:
  - `create_output_path()` chooses auto mode (`$HOME/lttng-traces/...`) vs explicit `opt_output_path`.
  - `create_lttng_rundir_with_perm()` creates/chowns/chmods run directories, using `tracing_group_name` when running as root.
- Dependencies:
  - Relay globals (`opt_output_path`, `tracing_group_name`) plus common path, exception, and group-id helpers.
- Integration role:
  - `main.cpp` uses `create_output_path()` for fd-tracker unlink area and session output roots.
  - Listener thread uses `create_lttng_rundir_with_perm()` before publishing dynamic port files.
- Risks:
  - Throws exceptions on rundir failures; callers must tolerate that.
  - Root-only permission logic changes group ownership and mode, so group-name configuration directly affects visibility.
- Study notes:
  - Small file, but it explains where relay output defaults come from.

## `sources/lttng-tools/src/bin/lttng-relayd/utils.hpp`
- Purpose: declarations for relayd-specific path/rundir helpers.
- Important symbols/config:
  - `create_output_path()`, `create_lttng_rundir_with_perm()`.
- Dependencies:
  - None beyond implementation.
- Integration role:
  - Shared by main, session, and listener code.
- Risks:
  - No explicit error-type contract beyond returned `char *` and throwing implementation.
- Study notes:
  - Straightforward header.

## `sources/lttng-tools/src/bin/lttng-relayd/viewer-session.cpp`
- Purpose: implements live viewer session creation, attach/detach to relay sessions, current trace chunk tracking, and cleanup of associated viewer streams.
- Important symbols/config:
  - Viewer ids come from `last_viewer_session_id`.
  - `viewer_session_set_trace_chunk_copy()` copies the relay session’s current chunk rather than sharing it directly.
  - `viewer_session_attach()` marks `session->viewer_attached`, adds the session to `vsession->session_list`, and eagerly creates viewer streams with `make_viewer_streams()`.
  - `viewer_session_close_one_session()` releases all viewer streams for a relay session and detaches.
- Dependencies:
  - `live`, `viewer-stream`, `session`, `stream`, `ctf-trace`, URCU iteration.
- Integration role:
  - Bridges relay session state into live-viewer-facing state.
  - Chunk copy semantics match the “viewer catches up to newest available chunk” design described in the header.
- Risks:
  - Attach assumes one viewer attachment per relay session (`session->viewer_attached` boolean), which limits concurrency by design.
  - Cleanup scans global `viewer_streams_ht`; TODO comment notes this is not an efficient indexing strategy.
- Study notes:
  - The eager viewer-stream creation during attach is important: it prevents relay streams from disappearing before viewers announce them.

## `sources/lttng-tools/src/bin/lttng-relayd/viewer-session.hpp`
- Purpose: declares `relay_viewer_session` and viewer-session lifecycle/attach APIs.
- Important symbols/config:
  - Core fields: `session_list`, `unannounced_stream_list`, `viewer_session_n`, `current_trace_chunk`.
  - Comments define how viewer sessions track the most recent chunk, not necessarily the one current viewer streams still point to.
- Dependencies:
  - Viewer ABI, session state, hashtable and trace chunk types.
- Integration role:
  - Data model for live-viewer attachment and chunk-transition policy.
- Risks:
  - Header explicitly states the design limits each relay session to at most one viewer session.
- Study notes:
  - The comment block on `current_trace_chunk` is the most useful summary of live-viewer chunk semantics in this subset.
