## `sources/lttng-tools/src/common/session.hpp`
Declares `session_validate_name(const char *name)`, a narrow validation entry point for session names. Purpose is only visible as forbidden-character checking, returning `0` on success and `-1` on invalid input. Integration role is likely as a shared precondition for CLI/sessiond/session serialization paths; study note: actual forbidden character set and length policy are not present here, so behavior must be confirmed in the implementation.

## `sources/lttng-tools/src/common/session.xsd`
XML schema for persisted/exported session configuration, versioned `2.12`. It models sessions, domains, channels, events, contexts, outputs, snapshot outputs, rotation schedules, and process-attribute trackers, with many comments explicitly mapping XML values to internal enums/structs such as `lttng_channel_allocation_policy`, `lttng_event_type`, `lttng_domain`, and `struct lttng_channel`.
Important configuration constraints are embedded here: `name_type` max length `255`, unsigned integer bounds, `blocking_timeout_type` range `[-1, 2147483648000]`, fixed enum strings for domain/event/output/trace-format values, and compatibility support for both new `process_attr_trackers` and legacy `trackers`.
Integration role is ABI/schema compatibility between tools and saved session documents. Risks: schema and in-memory enum drift, duplicated “legacy” paths increasing parser complexity, and many optional/defaulted fields that can change semantics if defaults diverge from code.

## `sources/lttng-tools/src/common/sessiond-comm/agent.hpp`
Defines the packed wire protocol used to communicate with logging agents. Core symbols are `enum lttcomm_agent_command`, `enum lttcomm_agent_ret_code`, and packed payloads like `lttcomm_agent_hdr`, `lttcomm_agent_enable_event`, `lttcomm_agent_disable_event`, and list replies with flexible-array payloads.
Dependencies are `common/compiler.hpp`, `common/macros.hpp`, and `lttng/lttng.h` for constants like `LTTNG_SYMBOL_NAME_LEN`. Integration role is binary compatibility across processes/languages, so `LTTNG_PACKED` and fixed-size fields matter.
Risks: command/version skew, reliance on external string length constraints, and careful handling of `filter_expression_length` and flexible array payload sizing to avoid parsing bugs.

## `sources/lttng-tools/src/common/sessiond-comm/inet.cpp`
Implements IPv4 socket operations behind `lttcomm_proto_ops`: create, bind, connect, accept, listen, recvmsg, sendmsg, close, and timeout initialization. `connect_with_timeout()` uses nonblocking `connect()`, `poll()`, `CLOCK_MONOTONIC`, and `timespec_to_ms()`/`timespec_abs_diff()` to enforce an application-level timeout.
Important dependencies are `sessiond-comm.hpp`, `common/time.hpp`, `common/compat/time.hpp`, `common/common.hpp`, and environment-driven `lttcomm_get_network_timeout()`. `lttcomm_inet_init()` derives a default TCP timeout from `/proc/sys/net/ipv4/tcp_syn_retries` and `/proc/sys/net/ipv4/tcp_fin_timeout`.
Integration role is the IPv4 transport backend for the generic `lttcomm_sock` abstraction. Risks: partial-read semantics in `recvmsg` are special-cased differently for blocking vs `MSG_DONTWAIT`, error paths close sockets aggressively, and procfs-derived timeout heuristics are approximate Linux-specific behavior.

## `sources/lttng-tools/src/common/sessiond-comm/inet.hpp`
Public header for the IPv4 transport backend. Exposes procfs path macros, `LTTCOMM_INET_SYN_TIMEOUT_FACTOR`, exported global `lttcomm_inet_tcp_timeout`, and prototypes for all IPv4 socket operations plus `lttcomm_inet_init()`.
Integration role is to plug IPv4 into the generic sessiond communication layer declared in `sessiond-comm.hpp`. Study note: timeout units differ by API comment and usage (`network_timeout` is treated as milliseconds elsewhere; `lttcomm_inet_tcp_timeout` comment says seconds), so callers need care.

## `sources/lttng-tools/src/common/sessiond-comm/inet6.cpp`
IPv6 counterpart to `inet.cpp`, implementing `lttcomm_proto_ops` for `PF_INET6`. It mirrors the same create/bind/connect/listen/recvmsg/sendmsg/close structure, including nonblocking timed connect with `poll()`.
Dependencies and integration role are the same as IPv4, but this file notably lacks the timeout socket-option setup in `accept()` that IPv4 applies to accepted sockets. `recvmsg` also logs `"recvmsg inet"` rather than `"inet6"`, suggesting minor diagnostic inconsistency.
Risks: IPv4/IPv6 backend drift, especially accepted-socket timeout behavior; any bug fixed in one file must likely be duplicated in the other.

## `sources/lttng-tools/src/common/sessiond-comm/inet6.hpp`
Header declaring the IPv6 socket backend functions for the `lttcomm_sock` abstraction. It is thin and depends on `sessiond-comm.hpp` for shared types.
Integration role is parallel to `inet.hpp`; study note: unlike the IPv4 header, it has no exported timeout globals or init routine, so IPv6 relies purely on generic timeout handling and duplicated implementation logic in `inet6.cpp`.

## `sources/lttng-tools/src/common/sessiond-comm/relayd.hpp`
Defines the packed relay daemon wire protocol and versioned payload layouts. Important symbols include protocol version constants, relay command headers/data headers, stream/session status replies, versioned `add_stream` and `create_session` payloads, index transport structs, trace chunk commands, and configuration query/reply messages.
Dependencies include `common/index/ctf-index.hpp`, `common/optional.hpp`, `common/uuid.hpp`, and `lttng/lttng.h`. Flexible arrays and `LTTNG_OPTIONAL_COMM(...)` are used extensively for ABI-stable optional fields.
Integration role is high-stakes cross-process/network ABI. Risks are explicitly documented: backward compatibility around mispacked `new_chunk_id` in `lttcomm_relayd_rotate_streams`, version-conditional struct sizing via `lttcomm_relayd_index_len()`, and many variable-length name/path payloads that require exact size accounting.

## `sources/lttng-tools/src/common/sessiond-comm/sessiond-comm.cpp`
Implements generic socket creation/allocation helpers, URI-to-socket conversion, timeout option setters, port getters/setters, environment-based network-timeout initialization, and readable return-code conversion. It binds domain-specific creators through `net_families[]` and provides `lttcomm_alloc_relayd_sock()` for relay connections.
Important symbols are `NETWORK_TIMEOUT_ENV`, `network_timeout`, `lttcomm_create_sock()`, `lttcomm_alloc_sock_from_uri()`, `lttcomm_populate_sock_from_open_socket()`, and the `lttng::consumerd::commands::exceptions::error` constructor.
Integration role is the center of the transport abstraction for IPv4/IPv6 sockets and relayd sockets. Risks: `net_families[domain]` assumes enum-to-array index stability, only TCP URIs are accepted here, and `lttcomm_populate_sock_from_open_socket()` creates then swaps a temporary FD-driven socket object, so misuse of ops/fd lifetime would be subtle.

## `sources/lttng-tools/src/common/sessiond-comm/sessiond-comm.hpp`
Large internal protocol header for liblttng/libust/sessiond/consumerd communication. It defines sessiond command enums, relayd command enums, consumer command enums, socket domain/protocol enums, return codes, many packed request/reply structs, formatter specializations for logging, and exception type `lttng::consumerd::commands::exceptions::error`.
Important ABI surfaces are `lttcomm_session_msg`, `lttcomm_lttng_msg`, `lttcomm_consumer_msg`, `lttcomm_consumer_status_msg`, packed optional fields, flexible-array members, and protocol constants like `LTTNG_FILTER_MAX_LEN` and `LTTNG_SESSION_DESCRIPTOR_MAX_LEN`.
Integration role is foundational binary IPC ABI. Risks: enormous union-based message shapes are version-fragile, structure packing is mandatory, comments describe legacy/deprecated paths, and adding/reordering enum values affects stringification, validation, and remote compatibility.

## `sources/lttng-tools/src/common/shm.cpp`
Implements shared-memory helpers for UST/sessiond coordination. `shm_ust_get_mmap()` opens or creates a wait shm/file, truncates it to one page, mmaps it shared, and returns the mapping; `shm_create_anonymous()` creates a temporary POSIX shm object and immediately unlinks it.
Important internal logic is in `get_wait_shm()`, which works around `fs.protected_regular` by retrying without `O_CREAT` on `EACCES`, sets ownership/permissions differently for global vs user sessiond, and logs aggressively on failure.
Integration role is startup/registration synchronization between sessiond and applications. Risks: races around `shm_open`/`ftruncate`, Linux/systemd-specific filesystem behavior called out in comments, and permission/ownership mistakes would break tracing globally.

## `sources/lttng-tools/src/common/shm.hpp`
Minimal public header exposing `shm_ust_get_mmap()` and `shm_create_anonymous()`. Integration role is simply to share the shm utilities with other common/sessiond/UST-facing code; study note: semantics such as mmap size, ownership, and file-vs-shm behavior are only documented in the implementation.

## `sources/lttng-tools/src/common/snapshot.cpp`
Implements validation, equality, payload serialization/deserialization, and MI serialization for `lttng_snapshot_output`. Validation checks bounded null-terminated `ctrl_url`, `data_url`, and `name`; equality compares `max_size` plus all strings.
Important symbols are packed internal `lttng_snapshot_output_comm`, `lttng_snapshot_output_serialize()`, `lttng_snapshot_output_create_from_payload()`, and `lttng_snapshot_output_mi_serialize()`. Dependencies include payload APIs and MI writer helpers.
Integration role is moving snapshot output definitions across IPC/storage/UI layers. Risks: strict fixed-size payload assumption in deserialization (`view->buffer.size == sizeof(*comm)`), normalization of “unlimited” `max_size` during MI output, and dependence on `lttng_strncpy` to guarantee terminators.

## `sources/lttng-tools/src/common/snapshot.hpp`
Declares the snapshot-output helpers implemented in `snapshot.cpp`. It bridges opaque types like `lttng_payload_view`, `lttng_payload`, `lttng_snapshot_output`, and `mi_writer`.
Integration role is to keep snapshot output handling centralized rather than duplicating validation/serialization rules. Study note: API surface is small and intentionally utility-oriented.

## `sources/lttng-tools/src/common/spawn-viewer.cpp`
Implements `spawn_viewer()`, which chooses and `execvp()`s a trace viewer. Default selection prefers Babeltrace 2, falls back to Babeltrace 1 on `ENOENT`, and supports a user-provided viewer string split on spaces.
Important helpers are `parse_viewer_option()`, `alloc_argv_from_user_opts()`, and `alloc_argv_from_local_opts()`. Dependencies include build-time config paths `CONFIG_BABELTRACE_BIN` and `CONFIG_BABELTRACE2_BIN`.
Integration role is a CLI/runtime convenience layer for opening traces after recording. Risks: user-option parsing is simple space tokenization with no shell quoting support, `execvp()` replaces the process on success, and live-mode argument synthesis is hardcoded to `-i lttng-live`.

## `sources/lttng-tools/src/common/spawn-viewer.hpp`
Exports `spawn_viewer()` as `extern "C"` with `LTTNG_EXPORT`, with an explicit note that the symbol was accidentally made public before 2.12 and cannot be removed. Integration role is ABI preservation more than API design; study note: header documents the non-returning-on-success behavior.

## `sources/lttng-tools/src/common/stream-descriptor.cpp`
Implements typed file-descriptor I/O wrappers. `input_stream_descriptor::read()` requires an exact byte count, `read_some()` permits partial reads, and `output_stream_descriptor::write()` requires full writes.
Dependencies include `common/readwrite.hpp`, exception helpers, and formatted error messages. Integration role is exception-based, size-safe blocking I/O on top of raw FDs.
Risks: `write()` treats short writes as failure, so it assumes blocking descriptors; `read_some()`/`write()` guard against size arguments exceeding the underlying `lttng_read`/`lttng_write` return type range.

## `sources/lttng-tools/src/common/stream-descriptor.hpp`
Declares `input_stream_descriptor`, `output_stream_descriptor`, and combined `stream_descriptor`, all layered over `file_descriptor`. Important details are explicit raw-fd constructors, deleted copy operations, custom move assignment to handle the virtual base, and blocking-I/O semantics in comments.
Integration role is RAII plus typed intent for read-only/write-only/bidirectional descriptors. Study note: inheritance is shaped partly by old GCC limitations, which explains some boilerplate.

## `sources/lttng-tools/src/common/stream-info.cpp`
Implements accessors and payload serialization/deserialization for stream memory-usage reporting types. C-style getter APIs return `enum lttng_data_stream_info_status`, while C++ methods on `lttng_data_stream_info_sets` serialize vectors of sets/streams into `lttng_payload`.
Important symbols are `lttng_data_stream_info_get_*`, `lttng_data_stream_info_set_get_*`, `lttng_data_stream_info_sets::serialize()`, and `create_from_payload()`. Dependencies include `binary_view`, dynamic buffers, payload types, and `nonstd::optional`-backed CPU IDs.
Integration role is sessiond/client transport for channel data-stream information, especially memory-usage reporting. Risks: deserialization trusts buffer shape and advances `offset` without visible explicit bounds checks here, so safety depends on `binary_view` behavior and upstream framing.

## `sources/lttng-tools/src/common/stream-info.hpp`
Defines the in-memory model for stream info: `lttng_data_stream_info`, `lttng_data_stream_info_set`, and `lttng_data_stream_info_sets`. Fields capture optional CPU id, current/max memory usage, application bitness, owner pid/uid, per-PID vs per-UID mode, and vectors of streams/sets.
Integration role is a C++ backing model for the C API and payload serialization layer. Study note: owner identity is a union keyed by `is_per_pid`, so callers must respect that discriminator.

## `sources/lttng-tools/src/common/string-utils/c-string-view.hpp`
Defines `lttng::c_string_view`, a lightweight nullable view over a null-terminated C string. It supports implicit construction from `const char *` and `std::string`, boolean conversion, iteration, `len()`, `str()`, `startsWith()`, comparisons across `const char *`/`std::string`/`c_string_view`, and `std::hash`.
Important dependencies are `common/format.hpp` and `common/type-traits.hpp`. Integration role is ergonomic logging/comparison of C strings without ownership.
Risks: many methods require non-null `_str` but only comments enforce that; `startsWith()`/`len()`/iteration on a null view would be invalid.

## `sources/lttng-tools/src/common/string-utils/format.hpp`
Single macro header defining `MAX_INT_DEC_LEN(val)` as an upper bound for decimal textual length of an integer-like value. Integration role is compile-time buffer sizing, notably in trace-chunk naming/logging paths. Study note: it is intentionally conservative, not exact.

## `sources/lttng-tools/src/common/string-utils/string-utils.cpp`
Implements miscellaneous string helpers: star-only glob normalization/detection, selective unescaping, delimiter-aware splitting with optional delimiter escaping, freeing/counting arrays of strings, and append helpers `strutils_append_str()` / `strutils_appendf()`.
Important behavior details: `strutils_split()` preserves empty substrings, only treats `\delim` specially when `escape_delim` is true, and uses `lttng_dynamic_pointer_array`. The star-glob helpers only understand `*`, not full glob syntax.
Integration role is utility parsing/building for CLI and config-like inputs. Risks: semantics are deliberately narrow and easy to misuse as a general parser; `strutils_appendf()` depends on `vsnprintf` sizing behavior and keeps old string unchanged only on success.

## `sources/lttng-tools/src/common/string-utils/string-utils.hpp`
Declares the string helper APIs from `string-utils.cpp`. Important exported ABI details are `C_LINKAGE` and `ATTR_FORMAT_PRINTF(2, 3)` on `strutils_appendf()`.
Integration role is straightforward shared utility exposure; study note: comments explain ownership rules for append helpers clearly, which matters for callers.

## `sources/lttng-tools/src/common/systemd-utils.cpp`
Implements Linux-only systemd readiness/stopping notifications via `NOTIFY_SOCKET`; non-Linux builds compile no-op stubs. `get_notify_socket_path()` validates absolute or abstract UNIX socket syntax, and `notify()` sends datagrams with `MSG_NOSIGNAL`.
Dependencies include secure getenv, `file_descriptor` RAII, and `c_string_view`. Integration role is daemon lifecycle signaling to systemd without hard dependency on libsystemd.
Risks: Linux abstract socket handling depends on exact `sockaddr_un` sizing, long paths are rejected, and notifications silently become no-ops if environment validation fails.

## `sources/lttng-tools/src/common/systemd-utils.hpp`
Tiny header declaring `lttng::systemd::notify_ready()` and `notify_stopping()`. Integration role is to hide platform-specific implementation details behind a stable internal API.

## `sources/lttng-tools/src/common/task-executor.cpp`
Implements `lttng::scheduling::task_executor`, a background thread that drives a `scheduler` using an `eventfd`, `timerfd`, and `poller`. Constructor registers a scheduler callback that wakes the thread on newly scheduled tasks, arms poller callbacks for both wake sources, starts the thread, and waits for launch completion.
Important behavior: `_run()` registers the thread with URCU, sets a thread name, waits forever in the poller, calls `_scheduler.tick(now)`, and arms `_wake_timerfd` for the next deadline. `stop()` flips `_is_active`, wakes the thread, and joins.
Integration role is the runtime bridge between scheduling decisions and kernel wait primitives. Risks: callback/poller/thread interactions are subtle, wakeups are level-triggered through eventfd/timerfd semantics, and scheduler callback lifetime must not outlive the executor.

## `sources/lttng-tools/src/common/task-executor.hpp`
Declares `task_executor` as a non-copyable, non-movable final class holding `scheduler&`, worker thread, atomic active flag, `eventfd`, `timerfd`, `poller`, and a launch waiter. Integration role is clear separation of scheduling execution from scheduling policy.
Study note: constructor/destructor imply ownership of the worker thread, and `stop()` is the only shutdown API.

## `sources/lttng-tools/src/common/testpoint/testpoint.cpp`
Implements runtime testpoint support when `NTESTPOINT` is not defined. A constructor checks `LTTNG_TESTPOINT_ENABLE`; if set to `"1"`, global `lttng_testpoint_activated` is enabled. `lttng_testpoint_lookup()` resolves symbols with `dlsym(RTLD_DEFAULT, ...)`.
Integration role is dynamic testing/instrumentation hooks without hardwiring them into normal execution. Risks: environment-controlled activation is global, symbol lookup is string-based and untyped, and build-time `NTESTPOINT` completely removes the mechanism.

## `sources/lttng-tools/src/common/testpoint/testpoint.hpp`
Defines two testpoint mechanisms. `TESTPOINT(label)` emits a guaranteed assembler label for debugger breakpoints; `testpoint(name)` is the dynamic wrapper mechanism gated by `lttng_testpoint_activated`, with `TESTPOINT_DECL(name)` generating a cached symbol lookup wrapper.
Important details are the caching fields `static int (*tp)(void)` and `static int found`, plus comments explaining why assembler labels are reliable even under inlining/optimization.
Integration role is testing/debugging infrastructure. Risks: macro-heavy API, dynamic testpoint signatures are fixed to `int(void)`, and wrapper state is per call site/function-static.

## `sources/lttng-tools/src/common/thread.cpp`
Implements `lttng_thread_setname()` by copying into a bounded `LTTNG_PTHREAD_NAMELEN` buffer, forcing null termination, and calling `lttng_pthread_setname_np()`. Integration role is portable thread naming with truncation handled centrally.
Risk is minimal but explicit: names longer than platform limits are silently truncated, which can reduce observability.

## `sources/lttng-tools/src/common/thread.hpp`
Declares `lttng_thread_setname()`. Comment documents arbitrary-length input with truncation to platform limits, usually 16 bytes. Integration role is a tiny portability wrapper.

## `sources/lttng-tools/src/common/time.cpp`
Implements time utilities: UTF-8 locale support detection, `timespec_to_ms()`, `timespec_abs_diff()`, local-time formatting to ISO8601-ish and datetime strings, and a C++ wrapper returning `std::string`. UTF-8 support is initialized in a constructor and can be disabled with `LTTNG_NO_UTF_8=1`.
Dependencies include `common/time.hpp`, exception helpers, and locale APIs. Integration role spans timeout computations, logging, chunk naming, and user-visible unit selection.
Risks: formatting uses local time rather than UTC, `timespec_abs_diff()` converts via 64-bit nanoseconds and assumes ranges fit, and UTF-8 detection is heuristic (`LANG`/`setlocale` substring checks).

## `sources/lttng-tools/src/common/time.hpp`
Declares time constants, locale/formatting helpers, and time conversion APIs. Important macros include unit conversions and output unit strings such as `USEC_UNIT`, which depends on `locale_supports_utf8()`.
Integration role is shared numeric/time formatting infrastructure. Study note: API mixes C and C++ surfaces (`std::string` overload inside `lttng::utils`).

## `sources/lttng-tools/src/common/timerfd.cpp`
Implements RAII `lttng::timerfd` over Linux `timerfd_create` and `timerfd_settime`. It supports arming by absolute steady-clock time or relative duration and `reset()` by reading the expiration counter via inherited `stream_descriptor::read()`.
Dependencies include exception helpers and the stream/file-descriptor hierarchy. Integration role is kernel-backed wakeup timing, used directly by the task executor.
Risks: `reset()` blocks if called before expiration, relative conversion truncates to seconds plus remaining nanoseconds explicitly, and this code is Linux-specific.

## `sources/lttng-tools/src/common/timerfd.hpp`
Declares `lttng::timerfd` as a non-copyable/non-movable class inheriting `stream_descriptor`. Important API points are constructor default `TFD_CLOEXEC`, `settime()` overloads, and blocking `reset()` semantics called out in comments.
Integration role is a typed higher-level wrapper over timerfd FDs.

## `sources/lttng-tools/src/common/trace-chunk-registry.hpp`
Declares the trace chunk registry API, which maps `(session_id, chunk_id)` or anonymous session chunks to `lttng_trace_chunk` objects. Key operations are create/destroy, publish, find, existence query, anonymous find, and `put_each_chunk()`.
Important design note: registry does not conceptually own chunks forever; chunks unpublish themselves on last reference release, and callers must be RCU threads. Integration role is coordination of trace chunk identity across sessiond/consumerd/relayd.
Risks: lifecycle is subtle, especially around reference counting and RCU requirements; overloaded `publish_chunk()` semantics differ by whether `previously_published` is requested.

## `sources/lttng-tools/src/common/trace-chunk.cpp`
Large implementation of trace chunk lifecycle, directory/file ownership, naming, publishing, lookup, and deferred destruction. The core object tracks refcount, mutex, optional mode/id/timestamps/credentials/close command, directory handles, file lists, top-level subdirectories, and optional fd-tracker integration; registry elements embed chunks inside an RCU hash-table node.
Important behaviors include generated names from timestamps and chunk ids, owner vs user mode, credential-gated directory/file operations, rename/delete/move-to-completed close commands, fd-tracker-aware file-handle creation, and RCU-backed publication/lookup in `lttng_trace_chunk_registry`.
Integration role is central storage lifecycle management for local and remote trace outputs. Major risks are high complexity, concurrency across mutex/refcount/RCU domains, multiple ownership modes, many filesystem side effects, and compatibility-driven special cases such as anonymous chunks and no-op close command handling.

## `sources/lttng-tools/src/common/trace-chunk.hpp`
Public API for trace chunk operations. It declares creation, copying, id/timestamp/name accessors, credential setters, owner/user mode transitions, directory/file operations, close-command control, id comparison, and refcount management.
Important concepts documented here are owner vs user chunks, close-command enum values (`MOVE_TO_COMPLETED`, `NO_OPERATION`, `DELETE`), and status reporting via `enum lttng_trace_chunk_status`.
Integration role is the stable internal contract used by sessiond/consumerd/relayd-side code. Study note: comments are essential because many operations are only valid after mode/credential initialization and the API does not enforce sequencing at the type level.
