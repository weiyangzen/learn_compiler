## `sources/lttng-tools/src/common/argpar-utils/argpar-utils.cpp`
- Purpose: wraps `argpar_iter_next()` with LTTng-specific status mapping and consistent error logging. `format_arg_error_v()` turns `argpar_error` variants into human-readable messages, optionally prefixed by formatted context text.
- Important symbols: `parse_next_item()`, `format_arg_error_v()`, `WHILE_PARSING_ARG_N_ARG_FMT`, `ARGPAR_ITEM_DESTROY_AND_RESET`, `ARGPAR_ITER_NEXT_STATUS_*`, `ARGPAR_ERROR_TYPE_*`.
- Dependencies/integration: depends on vendor `argpar`, `common/error.hpp` logging, and string append helpers from `common/string-utils`. Used by higher-level CLI parsers that need “unknown option ends parsing” behavior.
- Risks/study notes: unknown-option handling is policy-driven via `unknown_opt_is_error`; `error_out` ownership is carefully transferred/destroyed; default switch branches `abort()`, so new upstream enum values require updates here.

## `sources/lttng-tools/src/common/argpar-utils/argpar-utils.hpp`
- Purpose: public interface for the argpar wrapper layer. Defines `parse_next_item_status` and exposes `parse_next_item()` with printf-format checking.
- Important symbols: `PARSE_NEXT_ITEM_STATUS_*`, `WHILE_PARSING_ARG_N_ARG_FMT`, `fmt::formatter<parse_next_item_status>`, `ATTR_FORMAT_PRINTF(7, 8)`.
- Dependencies/integration: bridges C argpar APIs into code that also uses `fmt` formatting and LTTng macros; formatter specialization makes status enums loggable/printable in C++ code.
- Risks/study notes: contract says `*item` is always destroyed/reset on entry and `error_out` must be freed by caller on error; header embeds policy documentation that callers must follow.

## `sources/lttng-tools/src/common/binary-view.hpp`
- Purpose: C++ typed, non-owning view over raw binary memory for protocol/file decoding without copies.
- Important symbols: template `lttng::binary_view<ValueType>`, constructor size checks, `operator[]`, `value()`, architecture-specific unaligned access branch, exception macros `LTTNG_THROW_INVALID_ARGUMENT_ERROR` / `LTTNG_THROW_OUT_OF_RANGE`.
- Dependencies/integration: relies on `common/exception.hpp`, `fmt::format`, trivially-copyable constraint, and `std::memcpy` fallback for non-x86/ppc architectures.
- Risks/study notes: constructor rejects null data even for zero count; `begin()` may be unaligned; `operator[]` returns by value, not reference; size check uses `count * sizeof(ValueType)` without visible overflow guard.

## `sources/lttng-tools/src/common/buffer-view.cpp`
- Purpose: implements non-owning byte-slice helpers used for safe deserialization from raw buffers and dynamic buffers.
- Important symbols: `lttng_buffer_view_init`, `lttng_buffer_view_from_view`, `lttng_buffer_view_from_dynamic_buffer`, `lttng_buffer_view_contains_string`, `lttng_buffer_view_is_valid`.
- Dependencies/integration: logs malformed slicing attempts through `ERR`, depends on `lttng_dynamic_buffer` and `lttng_strnlen`; heavily used by payload/channel/condition deserializers.
- Risks/study notes: `lttng_buffer_view_init()` does no bounds validation and simply computes `src + offset`; validity requires `data != nullptr && size > 0`, so zero-length views are treated invalid; string check verifies both containment and exact expected NUL-terminated length.

## `sources/lttng-tools/src/common/buffer-view.hpp`
- Purpose: declares the byte-slice abstraction `lttng_buffer_view` and helper constructors/checkers.
- Important symbols: `struct lttng_buffer_view { const char *data; size_t size; }`, `lttng_buffer_view_*` APIs, string containment helper.
- Dependencies/integration: plain C-facing utility header used across serialization/deserialization code; forward-declares `lttng_dynamic_buffer`.
- Risks/study notes: documentation explicitly warns callers to validate derived views before access; API uses `ptrdiff_t len` and `-1` sentinel for “rest of buffer”.

## `sources/lttng-tools/src/common/bug.hpp`
- Purpose: defines `LTTNG_BUILD_RUNTIME_BUG_ON(EXPR)`, a hybrid compile-time/runtime fatal assertion.
- Important symbols: `__builtin_constant_p`, `static_assert(!_lttng_bug_constexpr_result, "BUG_ON triggered")`, fallback `std::abort()`.
- Dependencies/integration: intended for invariants that should fail at compile time when constant-foldable, otherwise abort at runtime.
- Risks/study notes: header uses `std::abort()` but does not include `<cstdlib>` here; macro evaluates `EXPR` at runtime when not constant; suitable for hard bugs, not user-input validation.

## `sources/lttng-tools/src/common/bytecode/bytecode.cpp`
- Purpose: manages growable allocation and emission of LTTng filter/capture bytecode plus relocation side data.
- Important symbols: `bytecode_init`, internal `bytecode_reserve`, `bytecode_push`, `bytecode_push_logical`, helpers for `GET_*` op emission, `lttng_bytecode_copy`.
- Dependencies/integration: depends on alignment helpers, `lttng_fls`, `LTTNG_FILTER_MAX_LEN`, and bytecode structs/opcodes from the paired header; feeds filter engines and event-expression capture generation.
- Risks/study notes: resizing rounds up to power-of-two / doubles capacity; absolute offsets are stored in 16-bit fields for some instructions, so code guards against exceeding filter max; several helpers allocate temporary instruction buffers then copy them into the bytecode arena.

## `sources/lttng-tools/src/common/bytecode/bytecode.hpp`
- Purpose: ABI/layout definition for the filter bytecode instruction set and builder API.
- Important symbols: packed operand structs (`field_ref`, `get_symbol`, `get_index_u64`, `logical_op`, etc.), `enum bytecode_op`, `struct lttng_bytecode_alloc`, push helper declarations, `bytecode_get_len()`.
- Dependencies/integration: includes `sessiond-comm.hpp` for `struct lttng_bytecode`; opcodes and packed layouts are binary-tooling relevant and consumed by other components that interpret serialized filters/capture bytecode.
- Risks/study notes: many offsets are absolute-from-bytecode-start and stored in narrow integer types; packed structs mean layout compatibility matters; zero-length `data[0]` flexible member style is deliberate C/C++ ABI detail.

## `sources/lttng-tools/src/common/channel.cpp`
- Purpose: channel object lifecycle, serialization/deserialization, default extended-attribute initialization, and flattening arrays of heap-backed channels into contiguous storage.
- Important symbols: `lttng_channel_copy`, `lttng_channel_create_internal`, `lttng_channel_create_from_buffer`, `lttng_channel_serialize`, `lttng_channel_set_default_extended_attr`, `lttng_channels_create_and_flatten_from_buffer`.
- Dependencies/integration: uses `lttng_buffer_view`, dynamic buffer/pointer array utilities, session daemon comm structs, optional-value macros, and public/internal channel structs.
- Risks/study notes: deserialization validates name containment with `lttng_buffer_view_contains_string`; flattening rewrites `attr.extended.ptr` to point inside a contiguous returned block, so later reallocation would be invalid; parsing cannot infer domain from payload, hence internal constructor path.

## `sources/lttng-tools/src/common/command-queue.hpp`
- Purpose: generic thread-safe command queue with `eventfd` wakeups and optional synchronous completion via internal waiter/waker plumbing.
- Important symbols: `command_base::_complete()`, private `_set_waker()`, template `command_queue<CommandType>`, `send()`, `send_and_wait()`, `pop()`, `try_pop()`, `wake_fd()`.
- Dependencies/integration: requires `CommandType` derive from `command_base`; integrates with `common/eventfd.hpp`, `common/waiter.hpp`, `nonstd::optional`, mutex, and deque.
- Risks/study notes: `pop()` decrements the eventfd even when queue is empty, assuming caller only pops after a wake event; completion is consumer-driven and easy to deadlock if `_complete()` is forgotten; queue is move-only friendly, copy-disabled.

## `sources/lttng-tools/src/common/common.hpp`
- Purpose: umbrella header re-exporting core common-layer facilities.
- Important symbols: includes `error.hpp`, `macros.hpp`, `readwrite.hpp`, `runas.hpp`, `time.hpp`.
- Dependencies/integration: convenience include for legacy/common codepaths; no logic of its own.
- Risks/study notes: broad include can hide true dependencies and increase rebuild surface.

## `sources/lttng-tools/src/common/compat/directory-handle.cpp`
- Purpose: cross-platform directory-handle abstraction that normalizes path-relative filesystem operations, with separate implementations for `*at()`/dirfd-capable platforms and path-string fallback platforms.
- Important symbols: creation/copy/refcount/release helpers, `lttng_directory_handle_*` file and directory operations, recursive mkdir/rmdir helpers, `create_directory_check_exists()`, `remove_directory_recursive()`, `run_as_*` delegation.
- Dependencies/integration: relies on credentials/run-as helpers, URCU refcounting, dynamic arrays/buffers, platform macros (`HAVE_DIRFD`), and many POSIX filesystem APIs.
- Risks/study notes: this is security/robustness-sensitive code; it explicitly blocks `/../` during recursive mkdir, works around NFS `mkdir` behavior by `stat`-before-`mkdir`, and has two distinct codepaths whose semantics should be compared carefully. In the fallback branch, the visible `sprintf(new_handle->base_path, ...)` before `new_handle` assignment looks suspicious and worth targeted review.

## `sources/lttng-tools/src/common/compat/directory-handle.hpp`
- Purpose: public API and type definitions for the directory-handle abstraction.
- Important symbols: `struct lttng_directory_handle` variant under `HAVE_DIRFD`, refcounted lifecycle APIs, create/open/unlink/rename/rmdir/stat helpers, recursive-remove flags enum.
- Dependencies/integration: used wherever code wants race-reduced, handle-relative filesystem access and optional credential switching.
- Risks/study notes: API docs explicitly separate “create directory” from “create handle” because races still exist; caller owns references via `get/put`; some semantics differ depending on fd-backed vs path-backed build.

## `sources/lttng-tools/src/common/compat/dirent.hpp`
- Purpose: tiny compatibility wrapper to get a directory stream’s underlying fd.
- Important symbols: `lttng_dirfd(DIR *)`, fallback access to `dir->dd_fd` or `dir->d_fd`.
- Dependencies/integration: abstracts platform struct layout differences for code that needs a dirfd-like value.
- Risks/study notes: fallback branches depend on non-portable `DIR` internals and compile-time macros selecting the correct field.

## `sources/lttng-tools/src/common/compat/endian.hpp`
- Purpose: OS portability layer for endian constants, byte-swap helpers, and host/network-endian conversion macros.
- Important symbols: platform branches for Linux/Cygwin, FreeBSD, Solaris, Apple; definitions for `htobe*`, `htole*`, `be*toh`, `le*toh`, `bswap_*`.
- Dependencies/integration: foundational ABI helper for serialized/binary data code across supported OSes.
- Risks/study notes: macro availability depends on libc/feature macros like `__USE_BSD`; unsupported OSes hard-error at compile time.

## `sources/lttng-tools/src/common/compat/errno.hpp`
- Purpose: fills in missing errno constants on some platforms.
- Important symbols: `#define ENODATA ENOATTR` when unavailable.
- Dependencies/integration: included by other compat headers needing a portable “no data” errno.
- Risks/study notes: semantic equivalence of `ENOATTR` and `ENODATA` is platform-convenience, not universal POSIX identity.

## `sources/lttng-tools/src/common/compat/getenv.hpp`
- Purpose: secure environment-variable access wrapper that refuses reads in setuid/setgid contexts.
- Important symbols: `lttng_is_setuid_setgid()`, `lttng_secure_getenv()`, `WARN(...)`.
- Dependencies/integration: used by codepaths that consult environment variables but must avoid privilege-escalation pitfalls.
- Risks/study notes: returns `nullptr` with warning instead of exposing environment; simple but security-relevant.

## `sources/lttng-tools/src/common/compat/mman.hpp`
- Purpose: normalizes `mmap` flag availability across OSes.
- Important symbols: `MAP_GROWSDOWN`, `MAP_ANONYMOUS` aliases on FreeBSD/Cygwin/Solaris.
- Dependencies/integration: lets memory-mapping code compile on platforms lacking Linux flag sets.
- Risks/study notes: compatibility is compile-time only; semantic behavior of substituted constants may differ.

## `sources/lttng-tools/src/common/compat/path.hpp`
- Purpose: exposes build-platform preferred path separator.
- Important symbols: `LTTNG_PATH_SEPARATOR`.
- Dependencies/integration: trivial portability helper for path formatting code.
- Risks/study notes: only captures separator character, not broader path semantics.

## `sources/lttng-tools/src/common/compat/paths.hpp`
- Purpose: provides `_PATH_DEVNULL` even on systems lacking `<paths.h>`.
- Important symbols: `_PATH_DEVNULL`.
- Dependencies/integration: low-level portability include for code opening `/dev/null`.
- Risks/study notes: assumes Unix-like `/dev/null` fallback.

## `sources/lttng-tools/src/common/compat/poll.cpp`
- Purpose: runtime implementation of a unified polling abstraction, with separate epoll-backed and poll-backed engines plus dynamic event-array resizing.
- Important symbols: `compat_epoll_*` or `compat_poll_*`, `resize_poll_event`, max-size discovery (`/proc/sys/fs/epoll/max_user_watches` or `RLIMIT_NOFILE`), update/shuffle logic for poll fallback.
- Dependencies/integration: tied to `compat/poll.hpp`, default poll-size config, logging, low-level I/O helpers, and platform feature macros.
- Risks/study notes: behavior deliberately tolerates some `epoll_ctl` errors (`EEXIST`, `ENOSPC`, `EPERM`, `ENOENT`) as non-fatal; poll fallback compacts active entries after `poll()` to emulate epoll-style result iteration; `nb_fd == 0` is treated as invalid wait.

## `sources/lttng-tools/src/common/compat/poll.hpp`
- Purpose: public compatibility façade over `epoll` or `poll`, with shared macros and data-access conventions.
- Important symbols: `lttng_poll_event` typedef alias, `LPOLL*` event constants, `lttng_poll_create/add/del/mod/wait`, accessor macros `LTTNG_POLL_GETFD/GETEV/GETNB`, init/reset/clean helpers.
- Dependencies/integration: included by event-loop code that wants one API independent of backend.
- Risks/study notes: macro-heavy design hides backend differences; `LTTNG_CLOEXEC` is emulated differently depending on epoll availability; callers should respect that `GETNB`/event arrays mean slightly different internal things per backend.

## `sources/lttng-tools/src/common/compat/pthread.hpp`
- Purpose: portable wrappers for thread naming/getting thread names across libc/OS variants.
- Important symbols: `lttng_pthread_setname_np`, `lttng_pthread_getname_np`, `LTTNG_PTHREAD_NAMELEN`, multiple feature-test branches, Linux `prctl` fallback.
- Dependencies/integration: used by threading code that wants best-effort naming without scattering platform ifdefs.
- Risks/study notes: name length policy is normalized to return `ERANGE` for too-long names; unsupported platforms return `-ENOSYS`; success/error conventions follow the underlying API imperfectly across branches.

## `sources/lttng-tools/src/common/compat/socket.hpp`
- Purpose: portability wrappers for socket behaviors: no-SIGPIPE `recvmsg`, credential passing/reading, and Solaris ancillary-data helpers.
- Important symbols: `lttng_recvmsg_nosigpipe`, `LTTNG_SOCK_CREDS`, `lttng_sock_cred`, `LTTNG_SOCK_{SET,GET}_*`, platform-specific peer credential/PID helpers.
- Dependencies/integration: used by Unix-domain-socket IPC code where peer identity and signal-safe I/O matter.
- Risks/study notes: non-`MSG_NOSIGNAL` path manipulates thread signal masks and pending `SIGPIPE`; Solaris and BSD credential acquisition differ significantly; visible Solaris helper `lttng_get_unix_socket_peer_pid` calls `getpeerucred(s, ...)` with an apparent wrong variable name, worth review.

## `sources/lttng-tools/src/common/compat/string.hpp`
- Purpose: backfills missing libc string/bit helpers with consistent `lttng_*` names.
- Important symbols: `lttng_strnlen`, `lttng_strndup`, `lttng_fls`, `lttng_memrchr`.
- Dependencies/integration: foundational helpers reused widely by buffer, bytecode, and parsing code.
- Risks/study notes: fallback implementations are straightforward; `lttng_memrchr` uses signed `int i` with `size_t n`, so extremely large `n` is not ideal though probably irrelevant in practice here.

## `sources/lttng-tools/src/common/compat/tid.hpp`
- Purpose: portable thread-id getter.
- Important symbols: `lttng_gettid()`, Linux `syscall(__NR_gettid)` path, `getpid()` fallback.
- Dependencies/integration: used by logging/tracing/thread bookkeeping that wants kernel TID when available.
- Risks/study notes: fallback collapses TID to PID on unsupported systems, so callers must not assume uniqueness among threads there.

## `sources/lttng-tools/src/common/compat/time.hpp`
- Purpose: portable `clock_gettime` wrapper, especially for older macOS.
- Important symbols: Apple-only typedefs/macros, `lttng_clock_gettime()`, Mach clock service usage, fallback direct `clock_gettime`.
- Dependencies/integration: timekeeping code can call `lttng_clock_gettime` uniformly.
- Risks/study notes: Apple branch maps `CLOCK_REALTIME`/`CLOCK_MONOTONIC` to Mach clock ids and rejects others with `EINVAL`; resource cleanup via `mach_port_deallocate` matters.

## `sources/lttng-tools/src/common/compiler.hpp`
- Purpose: compiler-version compatibility macro for flexible array members in affected GCC releases.
- Important symbols: `LTTNG_FLEXIBLE_ARRAY_MEMBER_LENGTH`.
- Dependencies/integration: headers defining ABI structs can use this macro to choose `0` vs empty flexible array declarator.
- Risks/study notes: specifically documents GCC 6.1-7.4 bug turning flexible-array-containing types into non-POD; ABI/layout-sensitive workaround.

## `sources/lttng-tools/src/common/conditions/buffer-usage.cpp`
- Purpose: implementation of high/low buffer-usage trigger conditions and their evaluations, including validation, serialization, deserialization, equality, MI output, and getters/setters.
- Important symbols: `lttng_condition_buffer_usage_*`, `init_condition_from_payload`, `lttng_evaluation_buffer_usage_*`, `IS_USAGE_CONDITION`.
- Dependencies/integration: plugs into generic condition framework, session-name validation, dynamic payload buffers, MI writer, and payload/buffer-view deserialization.
- Risks/study notes: exactly one threshold mode is allowed (`ratio` xor `bytes`); domain must be explicitly set; deserialization checks NUL termination and name length bounds before populating objects.

## `sources/lttng-tools/src/common/conditions/condition.cpp`
- Purpose: base framework for condition object lifetime, validation, serialization, equality, payload factory dispatch, and MI serialization.
- Important symbols: `lttng_condition_get/put/destroy`, `lttng_condition_validate`, `lttng_condition_serialize`, `lttng_condition_create_from_payload`, `lttng_condition_type_str`, `condition_destroy_ref`.
- Dependencies/integration: central dispatcher to condition subtype constructors for buffer usage, session consumed size, session rotation, and event-rule matches; uses URCU refcounting.
- Risks/study notes: subtype callbacks are mandatory for correctness; new `lttng_condition_type` values require switch updates here; unknown type from payload is treated as invalid.

## `sources/lttng-tools/src/common/conditions/event-rule-matches.cpp`
- Purpose: most complex condition subtype here; represents “event rule matches” triggers, serializes capture descriptors/event expressions, deserializes them, generates capture bytecode, and decodes MessagePack capture payloads into typed event field values.
- Important symbols: `serialize_event_expr`, `event_expr_from_payload`, `lttng_condition_event_rule_matches_*`, `lttng_evaluation_event_rule_matches_*`, capture descriptor storage/destructor, many MessagePack decoding helpers (`event_field_value_from_obj`, enum/blob decoders).
- Dependencies/integration: ties together event rules, event expressions, bytecode generation, dynamic pointer arrays, `msgpack`, and event-field-value APIs; this is the bridge from runtime capture payload bytes to higher-level typed values.
- Risks/study notes: supported capture descriptors are restricted by event-rule type; MessagePack map schema for enums/BLOBs is hard-coded and binary-format sensitive; decoding assumes root array ordering matches capture descriptor order; several error paths are defensive and worth keeping aligned with producer-side encoding.

## `sources/lttng-tools/src/common/conditions/session-consumed-size.cpp`
- Purpose: implements session-consumed-size trigger conditions/evaluations.
- Important symbols: `lttng_condition_session_consumed_size_*`, `init_condition_from_payload`, `lttng_evaluation_session_consumed_size_*`, `IS_CONSUMED_SIZE_CONDITION`.
- Dependencies/integration: same generic condition framework pattern as other subtypes; uses session-name validation, payload serialization, and MI output.
- Risks/study notes: only threshold-in-bytes mode exists here; validation requires both session name and threshold; deserialization checks header size, name length bound, view validity, and NUL termination.

## `sources/lttng-tools/src/common/conditions/session-rotation.cpp`
- Purpose: shared implementation for session-rotation ongoing/completed conditions and evaluations, including optional archive-location payload for completed rotations.
- Important symbols: `rotation_condition_template`, `rotation_evaluation_template`, `lttng_condition_session_rotation_*`, `lttng_evaluation_session_rotation_*`, `is_rotation_condition/evaluation`.
- Dependencies/integration: depends on generic condition/evaluation framework, session name validation, trace archive location serialization/deserialization, and MI output.
- Risks/study notes: ongoing/completed are differentiated entirely by type field; completed evaluation may carry a refcounted archive location; payload factory logic must stay consistent with location presence flag.

## `sources/lttng-tools/src/common/config/config-internal.hpp`
- Purpose: tiny internal wrapper around libxml writer state.
- Important symbols: `struct config_writer { xmlTextWriterPtr writer; }`.
- Dependencies/integration: internal config/XML emission code likely passes this wrapper instead of raw libxml pointers.
- Risks/study notes: ABI is intentionally minimal; ownership/lifetime semantics are not defined here.

## `sources/lttng-tools/src/common/config/config-session-abi.hpp`
- Purpose: declares the exported string constants forming the XML/session configuration vocabulary and some externally visible ABI names.
- Important symbols: large set of `extern const char *const config_element_*`, `config_domain_type_*`, `config_buffer_type_*`, `config_event_type_*`, `config_event_context_*`, many marked `LTTNG_EXPORT`.
- Dependencies/integration: this is ABI/schema-relevant: serializers/parsers and external consumers rely on exact token names for config files and machine interfaces.
- Risks/study notes: additions/renames are compatibility-sensitive; the header is effectively a schema dictionary for session configuration and should be reviewed alongside any config-format evolution.
