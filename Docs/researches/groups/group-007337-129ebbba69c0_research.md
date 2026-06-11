## `sources/lttng-tools/src/common/tracepoints.cpp`
- Purpose: runtime discovery and `dlopen`/`dlclose` of tracepoint provider shared objects by basename.
- Important symbols: `split_paths()` parses colon-separated env vars; `get_tp_search_paths()` builds ordered unique search roots from `LTTNG_TP_PATH`, `LD_LIBRARY_PATH` with `/lttng` suffix, then `LTTNG_LIB_DIR`; `tracepoints_find_all()` filters existing regular files; `tracepoints_load()` tries each candidate with `RTLD_NOW`; `lttng::tracepoints::details::tracepoints_unload()` is the deleter hook.
- Dependencies: secure env access via `lttng_secure_getenv`, logging via `DBG_FMT`/`WARN_FMT`, ownership wrapper via `make_unique_wrapper`, POSIX `stat(2)`, `dlopen(3)`, `dlclose(3)`.
- Integration role: gives callers a RAII handle for optional provider modules without exposing manual `dlclose`.
- Risks: file test uses `statbuf.st_mode & S_IFREG` instead of `S_ISREG`, so type checking is looser than usual; symlink acceptance is claimed in logs/comments but `stat()` follows links rather than inspecting link type; final warning logs `dlerror()` after all attempts, which may be stale/null if no candidate paths existed.
- Study notes: search precedence is explicit and de-duplicated, so environment configuration directly controls provider resolution order.

## `sources/lttng-tools/src/common/tracepoints.hpp`
- Purpose: public declaration of the tracepoint-provider loading API and its custom deleter contract.
- Important symbols: `lttng::tracepoints::details::tracepoints_unload(void *)`; `tracepoints_load(const char *basename)` returning `std::unique_ptr<void, ...>`.
- Dependencies: `common/make-unique-wrapper.hpp` for the deleter type machinery.
- Integration role: header-only contract used by code that needs late-bound tracepoint provider libraries.
- Risks: raw `void *` handle keeps the API generic but type-unsafe; consumers must understand that success/failure is encoded as null/non-null unique pointer payload.
- Study notes: the deleter type is part of the function signature, so ABI changes here would ripple widely.

## `sources/lttng-tools/src/common/tracker.cpp`
- Purpose: creation, validation, serialization, deserialization, hashing, equality, copying, and destruction of process-attribute tracker values.
- Important symbols: packed wire structs `process_attr_tracker_values_comm_header` and `process_attr_tracker_value_comm`; validation helpers `is_virtual_process_attr()` and `is_value_type_name()`; conversion entrypoint `process_attr_value_from_comm()`; collection APIs `lttng_process_attr_values_*`; per-value helpers `process_attr_value_copy/hash/equal/destroy`.
- Dependencies: dynamic pointer arrays, buffer views/buffers, LTTng public enums/errors, sessiond comm integral representation, hashtable hash helpers.
- Integration role: defines the in-memory and on-wire representation of tracker filter values exchanged with other components.
- Risks: GNU `typeof` in macros reduces portability; protocol parsing trusts packed integer fields after only size-based checks; value/domain compatibility rules are strict and reject unsupported combinations, so callers must pass domain/process-attr/value-type consistently.
- Study notes: name-valued entries are the only ones carrying trailing payload bytes; ownership is carefully transferred with `strdup`/destroy hooks, and collection reset cascades through the pointer-array destructor.

## `sources/lttng-tools/src/common/tracker.hpp`
- Purpose: declarations and core data structures for process-attribute tracker values and collections.
- Important symbols: `struct process_attr_value`, `struct lttng_process_attr_values`, serialization/deserialization APIs, equality/hash/copy/destruction helpers, `process_attr_value_from_comm()`.
- Dependencies: `buffer-view.hpp`, `dynamic-array.hpp`, `sessiond-comm.hpp`, LTTng tracker/error headers.
- Integration role: shared contract between tracker implementation and any code serializing tracker filters to/from session daemon protocol buffers.
- Risks: public struct layout exposes raw owning `char *` fields, so lifetime discipline depends on always using the provided copy/destroy helpers.
- Study notes: `_lttng_process_attr_values_get_count()` is intentionally prefixed to avoid collision with a public API name.

## `sources/lttng-tools/src/common/trigger.cpp`
- Purpose: lifecycle, reference counting, serialization, MI export, copying, registration state, and bytecode generation for triggers and trigger collections.
- Important symbols: `lttng_trigger_create/validate/destroy/get/put`; payload round-trip via `lttng_trigger_create_from_payload()` and `lttng_trigger_serialize()`; collection APIs `lttng_triggers_*`; ownership/credential helpers; domain restriction query; `lttng_trigger_generate_bytecode()`; MI serializers.
- Dependencies: condition/action internal APIs, credentials, optional values, dynamic arrays, payload views, pthread mutexes, URCU refs, MI writer, error-query callbacks.
- Integration role: central orchestration object connecting a condition, an action, credentials, hidden/registered state, and optional tracer bytecode requirements.
- Risks: concurrency is partially manual; `registered` requires external locking discipline and misuse is guarded only by assertions; `lttng_triggers_mi_serialize()` sorts with `qsort(..., count, ...)` even though anonymous triggers are skipped and only a smaller array may be populated, which looks like a likely bug; many parse/serialize paths treat malformed lengths as corruption and fail hard.
- Study notes: copy is implemented by serializing/deserializing condition and action separately, not by shallow duplication; hidden triggers are intentionally filtered out from MI output and removable from collections.

## `sources/lttng-tools/src/common/type-traits.hpp`
- Purpose: small template utility for compile-time membership tests.
- Important symbols: `lttng::traits::is_one_of<T, Ts...>`.
- Dependencies: standard `<type_traits>` only.
- Integration role: reusable meta-programming helper for template constraints or static assertions elsewhere in the codebase.
- Risks: none obvious; implementation is simple recursive specialization.
- Study notes: the trait inherits from `std::true_type`/`std::false_type`, so it works naturally with `::value` and modern trait composition.

## `sources/lttng-tools/src/common/unix.cpp`
- Purpose: AF_UNIX socket utilities for connect/listen/accept, blocking and non-blocking send/recv, fd passing, payload fd transfer, credential passing, and credential socket setup.
- Important symbols: `lttcomm_*_unix_sock` family; ancillary-data helpers for `SCM_RIGHTS`; payload helpers `_lttcomm_send_payload_view_fds_unix_sock()` and `_lttcomm_recv_payload_fds_unix_sock()`; `add_fds_to_payload()` converts received raw fds into `fd_handle`s.
- Dependencies: socket APIs, `sessiond-comm` constants, `fd_handle`, dynamic arrays, payload/payload-view abstractions, platform credential macros from `compat/socket.hpp`, logging/assertion macros.
- Integration role: low-level IPC transport layer for session daemon style local control channels, including binary-safe fd/credential transfer.
- Risks: many routines treat `sock == 0` as invalid because of `LTTNG_ASSERT(sock)` even though fd 0 is technically valid; partial I/O semantics differ between blocking and non-blocking variants and callers must handle `0` carefully; ancillary parsing assumes exact fd-count-sized control messages; platform-specific credential behavior is complex and easy to misuse.
- Study notes: non-blocking variants intentionally collapse `EAGAIN`/`EWOULDBLOCK` to `0`; payload fd sending pops handles from the view, so the view is consumed as part of transfer.

## `sources/lttng-tools/src/common/unix.hpp`
- Purpose: declarations for the UNIX-domain socket helper layer.
- Important symbols: socket lifecycle APIs, plain send/recv APIs, fd-passing APIs, payload fd APIs, credential send/recv APIs, `lttcomm_setsockopt_creds_unix_sock()`.
- Dependencies: socket compatibility layer plus payload types.
- Integration role: narrow C/C++ callable interface over the implementation in `unix.cpp`.
- Risks: the API surface mixes blocking and non-blocking calls with similar names; return-value conventions are syscall-like rather than exception-safe.
- Study notes: `lttcomm_send_unix_sock()` exposes a `quiet_on_closed` defaulted bool, which is one of the few C++-only conveniences in this otherwise C-style API.

## `sources/lttng-tools/src/common/urcu.hpp`
- Purpose: C++ RAII and iteration adapters over liburcu reader locks, lock-free hash tables, and RCU/list traversal.
- Important symbols: `details::read_lock`, `read_lock_guard`, `unique_read_lock`, `lfht_iteration_adapter`, `lfht_filtered_iteration_adapter`, `list_iteration_adapter`, `rcu_list_iteration_adapter`, `scoped_thread_registration`, `scoped_rcu_read_lock`, `is_list_empty()`.
- Dependencies: liburcu headers, common exception/assert/container helpers, standard mutex/iterator/type traits.
- Integration role: makes liburcu primitives usable with safer C++ idioms, especially ranged-for iteration while automatically holding read locks.
- Risks: iterators rely on underlying container lifetime and RCU rules; dereferencing end iterators throws; use of `std::iterator` is legacy and may warn on newer toolchains; `scoped_thread_registration` destructor always unregisters, so manual `unregister_thread()` must not be followed by another destructor-triggered unregister on a still-armed object.
- Study notes: `get_element_from_node()` abstracts both raw `cds_lfht_node` members and `lttng_ht_node`-derived members, which is the key bridge between LTTng’s wrappers and liburcu internals.

## `sources/lttng-tools/src/common/uri.cpp`
- Purpose: parse, normalize, compare, and stringify LTTng destination URIs for file and TCP/net transports.
- Important symbols: protocol table `proto_uri[]`; `get_uri_proto()`; `set_ip_address()` with numeric parse, `getaddrinfo()`, and localhost fallback; `set_default_uri_attr()`; `uri_parse()`; `uri_parse_str_urls()`; `uri_compare()`; `uri_to_str_url()`.
- Dependencies: defaults for control/data ports, `c_string_view`, address conversion/resolution APIs, path/socket constants, utility `utils_strdupdelim`.
- Integration role: canonical front door for turning CLI/config destination strings into `lttng_uri` arrays, including the special `net://` dual-URI control/data form.
- Risks: parser is hand-written and separator-sensitive; `atoi()` is used for ports without overflow diagnostics beyond range check; host resolution behavior depends on system resolver except for explicit localhost fallback; `uri_parse_str_urls()` increments `idx` by one after copying `ctrl_uri_count` elements, so when `ctrl_uri_count == 2` the subsequent data URI copy target would be wrong if that path were reachable.
- Study notes: equality avoids `memcmp()` specifically to dodge union padding issues; full filesystem paths are auto-promoted to `file://` only in `uri_parse_str_urls()`, not in bare `uri_parse()`.

## `sources/lttng-tools/src/common/uri.hpp`
- Purpose: packed URI data model and API declarations for URI parsing/comparison/stringification.
- Important symbols: enums `lttng_dst_type`, `lttng_uri_type`, `lttng_stream_type`, `lttng_proto_type`; packed `struct lttng_uri`; functions `uri_compare`, `uri_free`, `uri_parse`, `uri_parse_str_urls`, `uri_to_str_url`.
- Dependencies: `lttng/lttng.h` for `LTTNG_PATH_MAX`, `<netinet/in.h>` for address string sizes.
- Integration role: protocol-facing structure shared across parsing code and downstream transport/session configuration logic.
- Risks: packed struct implies ABI sensitivity; union member validity depends entirely on `dtype`.
- Study notes: `utype` currently only exposes destination mode; hop support is commented as future work.

## `sources/lttng-tools/src/common/userspace-probe.cpp`
- Purpose: manage userspace probe locations for functions and SDT tracepoints, including creation, copying, equality/hash, payload serialization/deserialization, flattening, MI export, and binary fd tracking.
- Important symbols: lookup-method factories/destroy/get-type; creation APIs `lttng_userspace_probe_location_function_create*` and `...tracepoint_create*`; equality/hash functions; payload serializers/deserializers for location subtype and lookup method; flatteners for contiguous in-memory forms; MI serializers; getters for binary path/name/fd/instrumentation.
- Dependencies: fd handles, dynamic/payload buffers, hashtable hash helpers, MI writer, alignment helper, string duplication helpers, userspace probe internal structs/enums, POSIX file APIs.
- Integration role: bridges user-facing probe specifications with transportable payloads and runtime-resolved binary references needed by downstream tracing components.
- Risks: multiple checks appear to use `if (!binary_fd)` after `fd_handle_create(binary_fd)`, which tests the integer fd instead of the handle pointer and misbehaves for fd `0`; `lttng_userspace_probe_location_create_from_payload()` asserts `lookup_method` non-null even though the deserializer explicitly uses `nullptr` for the default function lookup method, suggesting a bug in default-method payload handling; flattening stores internal pointers into the output buffer, so consumers must treat the flattened blob as self-contained and immovable.
- Study notes: equality intentionally includes device/inode comparison of opened binaries, not just path strings, which avoids false equality across replaced files; serialization pushes fd handles into payload side channels rather than embedding raw integers in the byte stream.
