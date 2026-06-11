## `sources/lttng-tools/src/common/mi-lttng.hpp`
- Purpose: public/common declaration surface for LTTng “machine interface” output, centered on `mi_writer` plus a very large catalog of XML/MI element names and serializers for sessions, domains, channels, events, snapshots, rotations, triggers, and error-query results.
- Important symbols: `mi_writer`, `mi_lttng_version_data`, `mi_lttng_error_query_callbacks`, string constants like `mi_lttng_element_*`, conversion helpers like `mi_lttng_loglevel_string()`, and writer lifecycle/helpers such as `mi_lttng_writer_create()`, `*_open_element()`, `*_write_element_*()`.
- Dependencies: `session-config.hpp`, error/exception/macro helpers, `lttng/lttng.h`, and many opaque LTTng ABI structs (`lttng_session`, `lttng_event`, `lttng_rotation_schedule`, `lttng_trace_archive_location`, etc.).
- Integration role: this is the contract other CLI/session tooling code uses to emit structured MI output; the exported constants also define the stable tag vocabulary consumers parse against.
- Risks/study notes: the API is stateful and manually paired (`open`/`close`, `is_open` booleans), so misuse can produce malformed output; this header is ABI-sensitive because it exposes exported symbols and raw structs; the `mi_writer_uptr` RAII alias throws on destroy failure, which is convenient in C++ callers but notable in error paths.

## `sources/lttng-tools/src/common/mint.cpp`
- Purpose: thin runtime wrapper around vendored `mint` markup processing, adding environment-controlled color policy and exception-to-string fallback behavior.
- Important symbols: internal `when()` cache, `lttng::mint()`, `mint_escape()`, and `mint_escape_ansi()`.
- Dependencies: `vendor/mint.hpp`, libc environment access (`getenv`), `std::once_flag`, `std::runtime_error`.
- Integration role: centralizes terminal-color policy for higher-level CLI formatting code instead of exposing vendored API details everywhere.
- Risks/study notes: `when()` is intentionally one-shot cached, so later environment changes are ignored; `NO_COLOR` overrides `LTTNG_TERM_COLOR`; markup parse failures are surfaced as plain text error strings instead of exceptions, so callers must treat output as user-visible text, not as guaranteed formatted content.

## `sources/lttng-tools/src/common/mint.hpp`
- Purpose: public wrapper API for the vendored mint formatter plus convenience overloads and helpers that combine mint processing with existing `lttng::format()`/`print()`.
- Important symbols: overload sets for `mint`, `mint_escape`, `mint_escape_ansi`, and templates `mint_format()` / `mint_print()`.
- Dependencies: `common/format.hpp`, `std::string`, forwarding utilities, and the implementation in `mint.cpp`.
- Integration role: provides the common formatting entry points used by C++ code that wants markup-aware terminal output without depending directly on vendor types.
- Risks/study notes: inline overloads depend on `std::strlen()` but this header does not include `<cstring>` directly, so it relies on transitive includes; the API deliberately returns strings, which keeps formatting simple but may allocate repeatedly in hot paths.

## `sources/lttng-tools/src/common/notification.cpp`
- Purpose: owns creation, serialization, deserialization, and accessor logic for `lttng_notification`, which couples a trigger with a condition evaluation.
- Important symbols: `lttng_notification_create()`, `lttng_notification_serialize()`, `lttng_notification_create_from_payload()`, `lttng_notification_destroy()`, and const/non-const getters for trigger/condition/evaluation.
- Dependencies: payload/payload-view utilities plus internal trigger/condition/evaluation serialization APIs.
- Integration role: forms the notification transport object exchanged between subsystems when trigger conditions are evaluated and reported.
- Risks/study notes: deserialization validates inner object sizes against the header length, so wire-format corruption is caught early; ownership is transferred into the notification object and explicitly released on error; the code assumes payload layout compatibility with `lttng_trigger_*` and `lttng_evaluation_*` serializers.

## `sources/lttng-tools/src/common/optional.hpp`
- Purpose: macro/template facility for “optional value” fields, especially in packed communication structs where sentinel values are undesirable or unsafe.
- Important symbols: `LTTNG_OPTIONAL(type)`, `LTTNG_OPTIONAL_COMM`, `LTTNG_OPTIONAL_INIT_*`, `LTTNG_OPTIONAL_SET`, `LTTNG_OPTIONAL_UNSET`, `LTTNG_OPTIONAL_GET`, `LTTNG_OPTIONAL_GET_PTR`, and the packed-safe helper templates in `namespace details`.
- Dependencies: `common/macros.hpp`, `<utility>`, `<stdint.h>`, plus `memcpy`/`memset` assumptions via transitive includes.
- Integration role: standardizes optional-field layout across in-memory code and IPC structs; multiple protocol structs in the repo depend on its exact field order (`is_set` at offset 0).
- Risks/study notes: the implementation is carefully written around packed/unaligned access using `memcpy`, which is the key design point; pointer-return helpers still expose the underlying member address directly, so callers must remain careful with packed storage; any layout change would be ABI-breaking for communication structs.

## `sources/lttng-tools/src/common/path.cpp`
- Purpose: path normalization helpers that go beyond `realpath(3)` by partially resolving existing prefixes and normalizing `//`, `.` and `..` even when the full path does not yet exist.
- Important symbols: `utils_partial_realpath()`, internal `expand_double_slashes_dot_and_dotdot()`, `_utils_expand_path()`, and public wrappers `utils_expand_path()` / `utils_expand_path_keep_symlink()`.
- Dependencies: `common/common.hpp`, `common/macros.hpp`, `common/path.hpp`, libc path/file APIs, `LTTNG_PATH_MAX`, and LTTng string helpers.
- Integration role: supports filesystem-facing code that needs deterministic absolute/canonicalized paths before creation time, which matters for session output paths and directory management.
- Risks/study notes: allocation and fixed-size-path handling are pervasive, so truncation checks are important here; only `ENOENT` is tolerated during partial resolution; the `keep_symlink` parameter name is easy to misread because the `true` branch actually calls `utils_partial_realpath()` and therefore resolves symlinks in the existing prefix.

## `sources/lttng-tools/src/common/path.hpp`
- Purpose: small declaration header for the path-expansion helpers implemented in `path.cpp`.
- Important symbols: `utils_expand_path()`, `utils_expand_path_keep_symlink()`, `utils_partial_realpath()`.
- Dependencies: none beyond C declarations.
- Integration role: common filesystem utility surface used by other subsystems without exposing the normalization internals.
- Risks/study notes: all functions return newly allocated `char *`, so ownership is manual and leak-prone if callers are careless.

## `sources/lttng-tools/src/common/payload-view.cpp`
- Purpose: implementation of lightweight, non-owning views over payload bytes plus coordinated iteration over attached file-descriptor handles.
- Important symbols: `lttng_payload_view_is_valid()`, the various `*_from_*()` constructors, `lttng_payload_view_get_fd_handle_count()`, and `lttng_payload_view_pop_fd_handle()`.
- Dependencies: `payload-view.hpp`, `payload.hpp`, buffer-view helpers, dynamic pointer arrays, and `fd_handle_get()`.
- Integration role: this is the read-side counterpart to `lttng_payload`; deserializers use nested views to parse subobjects while consuming fd handles in shared order.
- Risks/study notes: views created from another view intentionally share the same fd-handle iterator state; once the source payload/view changes, derived views become invalid; `pop_fd_handle()` acquires a new reference for the caller, so refcount discipline matters.

## `sources/lttng-tools/src/common/payload-view.hpp`
- Purpose: defines the `lttng_payload_view` structure and documents its ownership/iterator semantics.
- Important symbols: `struct lttng_payload_view`, creation helpers from payload/view/buffer/raw memory, and fd-handle accessors.
- Dependencies: `common/buffer-view.hpp`, `common/dynamic-array.hpp`, forward declarations of `lttng_payload` and `fd_handle`.
- Integration role: makes payload deserialization composable by letting aggregate objects hand restricted subviews to child parsers.
- Risks/study notes: the `_fd_handles` array is stored by value but not owned by the view; the private iterator-sharing rules are subtle and central to correct fd consumption order; comments make clear that a payload should be consumed through a view, not directly.

## `sources/lttng-tools/src/common/payload.cpp`
- Purpose: manages `lttng_payload`, which packages serialized bytes plus referenced `fd_handle` objects for IPC.
- Important symbols: `lttng_payload_init()`, `lttng_payload_copy()`, `lttng_payload_reset()`, `lttng_payload_clear()`, `lttng_payload_push_fd_handle()`.
- Dependencies: dynamic buffer/array helpers, `fd_handle_copy/get/put`, and error logging.
- Integration role: base transport container used by serializers that need to move both data and OS file descriptors between processes.
- Risks/study notes: copy duplicates fd handles rather than sharing raw ints; `clear()` preserves allocated capacity for reuse, while `reset()` fully releases resources; push acquires a reference on success, so callers must not assume ownership transfer without refcount effects.

## `sources/lttng-tools/src/common/payload.hpp`
- Purpose: declaration header for the payload transport object and lifecycle helpers.
- Important symbols: `struct lttng_payload` with `buffer` and private `_fd_handles`, plus init/copy/reset/clear/push APIs.
- Dependencies: dynamic array/buffer and `fd-handle.hpp`.
- Integration role: common ABI for message assembly before higher-level code turns it into views or sends it over sockets.
- Risks/study notes: comments clearly separate “reusable empty state” (`clear`) from full teardown (`reset`), which is important for long-lived buffers.

## `sources/lttng-tools/src/common/pipe.cpp`
- Purpose: thread-safe wrapper around unnamed pipes and FIFOs, with independent read/write state, mutex protection, close helpers, and fd release transfer.
- Important symbols: `lttng_pipe_open()`, `lttng_pipe_named_open()`, `lttng_pipe_close()`, `lttng_pipe_destroy()`, `lttng_pipe_read()`, `lttng_pipe_write()`, `lttng_pipe_release_readfd()`, `lttng_pipe_release_writefd()`, plus internal `_pipe_*` helpers.
- Dependencies: `pipe.hpp`, `common/common.hpp`, `fcntl`, `mkfifo`, `close`, `pthread_mutex_*`, and `lttng_read`/`lttng_write`.
- Integration role: gives older C code a safer pipe abstraction with explicit half-close semantics and synchronized concurrent access.
- Risks/study notes: `destroy()` asserts both mutexes are lockable, so calling it while another thread holds a pipe lock is a hard failure; `_pipe_set_flags()` only supports `O_NONBLOCK` and `FD_CLOEXEC`; ownership-transfer helpers mark the side closed by setting fd to `-1`, which callers must honor.

## `sources/lttng-tools/src/common/pipe.hpp`
- Purpose: declaration of the `lttng_pipe` abstraction and inline state/fd accessors.
- Important symbols: `enum lttng_pipe_state`, `struct lttng_pipe`, `uptr` alias, `lttng_pipe_is_read_open()`, `lttng_pipe_is_write_open()`, `lttng_pipe_get_readfd()`, `lttng_pipe_get_writefd()`, and public open/read/write/close/release functions.
- Dependencies: `common/macros.hpp`, `common/make-unique-wrapper.hpp`, pthread/sys types.
- Integration role: shared interface for code that needs POSIX pipes but wants state tracking and RAII support from C++.
- Risks/study notes: read/write state is separate from raw fd validity, so callers should prefer the helpers rather than inspecting `fd[]` directly.

## `sources/lttng-tools/src/common/poller.cpp`
- Purpose: C++ epoll wrapper that maps internal `event_type` flags to Linux epoll events and dispatches registered callbacks.
- Important symbols: `to_epoll_events()`, `from_epoll_events()`, `lttng::poller::{poller, add, modify, remove, poll, _epoll}`.
- Dependencies: `common/poller.hpp`, exception/error helpers, Linux `epoll_*` APIs.
- Integration role: newer event-driven code can depend on this instead of open-coded epoll bookkeeping.
- Risks/study notes: callbacks are stored by raw fd integer and dispatched after `epoll_wait`; `poll(timeout_ms)` rejects non-positive durations; callback code can call `remove()`/`modify()`, and because `_epoll()` iterates `_event_set` by reference with no extra stabilization, mutation during callback execution is the main behavior to review carefully.

## `sources/lttng-tools/src/common/poller.hpp`
- Purpose: public declaration of the `lttng::poller` abstraction, its event enum/bit operators, timeout types, and `fmt` formatter specialization.
- Important symbols: `poller::event_type`, `timeout_type`, `timeout_ms`, `event_callback`, `add/modify/remove/poll`, and `fmt::formatter<lttng::poller::event_type>`.
- Dependencies: exception/format helpers, `file-descriptor.hpp`, epoll headers, STL containers/chrono/function.
- Integration role: defines the small modern C++ polling API used by code that wants exceptions, RAII fd ownership, and human-readable logging of event sets.
- Risks/study notes: the type is intentionally non-copyable/non-movable; the formatter mirrors the bitmask logic and is useful for diagnostics; `event_type` is a byte-sized bitmask, so ABI and operator behavior are simple and explicit.

## `sources/lttng-tools/src/common/pthread-lock.hpp`
- Purpose: bridges raw `pthread_mutex_t` into a minimal C++ Mutex/lock-guard interface for transitional code.
- Important symbols: `lttng::pthread::details::mutex` and `lttng::pthread::lock_guard`.
- Dependencies: `common/exception.hpp`, `<mutex>`, `<pthread.h>`.
- Integration role: lets C++ code use RAII locking against existing pthread mutex fields without rewriting those data structures to `std::mutex`.
- Risks/study notes: `unlock()` aborts instead of throwing because it is used from destructors; `try_lock()` checks `errno` instead of the `pthread_mutex_trylock()` return code, which is a correctness risk because pthread APIs return error numbers directly.

## `sources/lttng-tools/src/common/random.cpp`
- Purpose: random-seed generation with tiered fallbacks: non-blocking true randomness when available, `/dev/urandom`, then pseudo-random synthesis from clocks/pid/hostname.
- Important symbols: platform-specific `getrandom_nonblock()`, `produce_pseudo_random_seed()`, `produce_random_seed_from_urandom()`, `lttng::random::production_error`, `produce_true_random_seed()`, `produce_best_effort_random_seed()`.
- Dependencies: error/format helpers, hashing utilities, stream descriptors, time/readwrite utilities, libc/syscall/random APIs, and `LTTNG_HOST_NAME_MAX`.
- Integration role: central entropy source for components that need seeds without duplicating platform-detection code.
- Risks/study notes: `produce_best_effort_random_seed()` appears to call `produce_random_seed_from_urandom()` without returning its result, so it falls through to the pseudo-random fallback even when `/dev/urandom` succeeds; the manual `syscall(SYS_getrandom, ...)` fallback also appears to overwrite `errno` incorrectly on failure.

## `sources/lttng-tools/src/common/random.hpp`
- Purpose: declaration header for the random-seed API and its custom exception type.
- Important symbols: `lttng::random::seed_t`, `production_error`, `produce_true_random_seed()`, `produce_best_effort_random_seed()`.
- Dependencies: `exception.hpp`, `<string>`, `<cstddef>`.
- Integration role: small public surface for callers that need either strict or best-effort seed production.
- Risks/study notes: comments are explicit about blocking/non-blocking expectations, which matter because the implementation has platform-dependent behavior.

## `sources/lttng-tools/src/common/readwrite.cpp`
- Purpose: robust wrappers around `read(2)` and `write(2)` that retry `EINTR` and continue until all requested bytes are transferred or a partial/error condition occurs.
- Important symbols: `lttng_read()` and `lttng_write()`.
- Dependencies: `readwrite.hpp`, `common/compat/errno.hpp`, POSIX `read`/`write`.
- Integration role: low-level I/O primitive reused by other abstractions such as pipes and stream descriptors.
- Risks/study notes: the wrappers reject counts larger than `SSIZE_MAX`; on error after a partial transfer, they return the number of bytes transferred instead of `-1`, so callers must treat “short read/write” as failure-capable, not only EOF.

## `sources/lttng-tools/src/common/readwrite.hpp`
- Purpose: declaration header for the EINTR/partial-transfer-safe read/write helpers.
- Important symbols: `lttng_read()`, `lttng_write()`.
- Dependencies: `common/macros.hpp`, `<unistd.h>`.
- Integration role: shared low-level API for consistent POSIX I/O behavior across the codebase.
- Risks/study notes: the contract explicitly says values lower than requested count indicate an error path may have occurred, which is stricter than naïve POSIX wrappers.

## `sources/lttng-tools/src/common/reference.hpp`
- Purpose: move-only RAII wrapper around a borrowed object reference plus custom cleanup action.
- Important symbols: `lttng::non_copyable_reference`, `make_non_copyable_reference()`, and the expectation that `CustomDeleter` expose a nested callable `deleter` type.
- Dependencies: `common/macros.hpp`, `<algorithm>`, `<utility>`.
- Integration role: useful where code wants “reference semantics with scoped cleanup” rather than ownership via `unique_ptr`.
- Risks/study notes: destructor always invokes the custom deleter unless `release()`/`reset()` has cleared the reference; move operations transfer cleanup responsibility; this is cleanup-oriented, not lifetime-owning, so misuse against shorter-lived referents would dangle immediately.

## `sources/lttng-tools/src/common/relayd/relayd.cpp`
- Purpose: major relay daemon client transport implementation, covering protocol negotiation, session creation, stream creation, metadata/index/data control messages, rotation, trace chunk operations, and configuration queries across multiple relayd protocol versions.
- Important symbols: helper gates `relayd_supports_chunks()` / `relayd_supports_get_configuration()`, transport helpers `send_command()` and `recv_reply()`, versioned `relayd_create_session_*()` and `relayd_add_stream_*()` variants, and public operations such as `relayd_version_check()`, `relayd_add_stream()`, `relayd_rotate_streams()`, `relayd_create_trace_chunk()`, `relayd_get_configuration()`.
- Dependencies: relayd/sessiond communication structs, endian helpers, trace chunk/index utilities, string helpers, dynamic buffer, `LTTNG_OPTIONAL`, and the socket ops vtable on `lttcomm_relayd_sock`.
- Integration role: this is the compatibility layer between session/consumer-side code and remote relayd protocol revisions, with extensive version branching based on `major/minor`.
- Risks/study notes: many paths translate protocol-specific success/error replies to generic `0/-1`, so detailed relayd error codes are often logged but not propagated; all wire structs are endian-converted explicitly and therefore ABI-sensitive; `send_command()` retries `sendmsg()` after failure before capturing the final error, which complicates failure semantics and may mask the original errno.

## `sources/lttng-tools/src/common/relayd/relayd.hpp`
- Purpose: declarations for the relayd client operations and the per-stream rotation position payload type.
- Important symbols: `struct relayd_stream_rotation_position` and all public `relayd_*` function prototypes.
- Dependencies: relayd/sessiond communication headers, trace chunk support, `lttng/session-descriptor.h`.
- Integration role: shared interface used by code that needs to talk to relayd without including the large implementation file.
- Risks/study notes: the API exposes several protocol-era concepts directly (`stream_id`, `chunk_id`, `trace_format`), so callers are tightly coupled to relayd wire semantics.

## `sources/lttng-tools/src/common/runas.cpp`
- Purpose: implements the privileged/unprivileged “run-as” worker model: marshal commands and file descriptors over a Unix socketpair to a forked helper, temporarily switch credentials, execute filesystem/ELF/filter operations, and return results.
- Important symbols: packed command/result structs (`run_as_data`, `run_as_ret`), command enum `run_as_cmd`, dispatch table `command_properties`, credential transitions `demote_creds()` / `promote_creds()`, worker lifecycle `run_as_create_worker_no_lock()` / `run_as_destroy_worker_no_lock()`, transport stages in `run_as_cmd()` / `handle_one_cmd()`, and public wrappers like `run_as_mkdirat()`, `run_as_openat()`, `run_as_extract_elf_symbol_offset()`, `run_as_generate_filter_bytecode()`.
- Dependencies: many common subsystems: directory handles, Unix socket fd passing, ELF helpers, filter parser/bytecode, credentials/sessiond comms, thread naming, utilities, and POSIX uid/gid/process APIs.
- Integration role: security boundary/helper for operations that must execute with another effective uid/gid while keeping the main process architecture intact.
- Risks/study notes: this file is heavily security- and ABI-sensitive because it serializes packed structs and passes live fds between processes; the worker is forked without `exec`, so post-fork cleanup correctness matters; on `EIO` the master restarts the worker but does not transparently rerun the failed command, so higher-level callers must tolerate a one-command failure window.

## `sources/lttng-tools/src/common/runas.hpp`
- Purpose: public declaration header for the run-as helper API and optional post-fork cleanup callback.
- Important symbols: `post_fork_cleanup_cb`, filesystem wrappers (`run_as_mkdir*`, `run_as_open*`, `run_as_unlink*`, `run_as_rmdir*`, `run_as_rename*`), ELF/filter helpers, and worker lifecycle functions.
- Dependencies: `common/macros.hpp`, sessiond comm declarations, POSIX integer/type headers.
- Integration role: narrow public surface used by higher-level daemons/components that need credential-shifted operations.
- Risks/study notes: behavior depends on whether the worker model is enabled (`LTTNG_DEBUG_NOCLONE` changes that in the implementation); output conventions follow the underlying syscalls closely, including `errno` propagation.

## `sources/lttng-tools/src/common/scheduler.hpp`
- Purpose: header-only task scheduler built on a min-heap of deadlines, supporting one-shot tasks and automatically rescheduled periodic tasks.
- Important symbols: `absolute_time`, `duration_ns`, `task`, `periodic_task`, `scheduler`, `scheduler::schedule()`, `scheduler::tick()`, callback registration via `add_task_scheduled_callback()`, and internal `task_heap`.
- Dependencies: logging/format/macros, `vendor/optional.hpp`, STL atomics/chrono/mutex/shared_ptr/vector/function.
- Integration role: reusable scheduling primitive for components that want explicit “tick” driven execution rather than threads/timers hidden inside the scheduler.
- Risks/study notes: task callbacks run outside the scheduler mutex, which is the right scalability choice; periodic tasks reschedule from `_last_tick + period`, so missed deadlines drift rather than replaying multiple missed invocations; cancellation is cooperative and protected by each task’s own mutex.

## `sources/lttng-tools/src/common/scope-exit.hpp`
- Purpose: small RAII helper to execute a `noexcept` callable when leaving scope.
- Important symbols: `lttng::scope_exit`, `make_scope_exit()`, and `details::is_invocation_noexcept`.
- Dependencies: `<utility>` and type traits via transitive includes.
- Integration role: localized cleanup/rollback utility for exception-safe code without introducing larger ownership helpers.
- Risks/study notes: the `static_assert` requiring a `noexcept` callable is the key contract; move construction transfers the armed state and disarms the source to avoid double execution.

## `sources/lttng-tools/src/common/session-descriptor.cpp`
- Purpose: implements creation, serialization, deserialization, mutation, and default-output logic for regular, snapshot, and live `lttng_session_descriptor` objects.
- Important symbols: descriptor structs for base/snapshot/live forms, URI helpers `uri_copy()` / `uri_from_path()`, constructors like `lttng_session_descriptor_*_create()`, serialization APIs `lttng_session_descriptor_serialize()` / `create_from_buffer()`, accessors/setters, `lttng_session_descriptor_set_default_output()`, and `lttng_session_descriptor_assign()`.
- Dependencies: defaults/error/macros/URI parsing, internal/public session-descriptor headers, `lttng_uri`, and time formatting.
- Integration role: this is the structured session-configuration object passed around before session creation and across serialization boundaries.
- Risks/study notes: serialized descriptor headers use raw packed fields and embedded URIs, so layout/enum stability matters; deserialization is defensive about null-terminated names and URI counts; `lttng_session_descriptor_assign()` appears to copy network URIs from `dst` instead of `src`, which looks like a real assignment bug in the network-output case.

## `sources/lttng-tools/src/common/session.cpp`
- Purpose: currently a minimal validation utility for session names.
- Important symbols: global `forbidden_name_chars` and `session_validate_name()`.
- Dependencies: `common.hpp`, `session.hpp`, libc string/allocation helpers.
- Integration role: centralizes at least one session-naming rule rather than scattering string checks through callers.
- Risks/study notes: validation is intentionally narrow here, only rejecting `/`; it duplicates the input with `strdup()` just to search for forbidden characters, which is simple but unnecessary work for a pure read-only check.
