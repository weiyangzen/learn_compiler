## `sources/lttng-tools/src/common/ctl/format.hpp`
- Purpose: `fmt::formatter` specializations for many LTTng control/ABI enums and objects so logs/debug output can stringify `lttng_*` values uniformly.
- Important symbols: enum formatters for `lttng_buffer_type`, `lttng_domain_type`, `lttng_loglevel_type`, `lttng_condition_type`, `lttng_action_type`, `lttng_error_code`; object formatters for `lttng_event_rule`, `lttng_condition`, `lttng_action`; helper serializers in `fmt::details` for event expressions, log level rules, probe locations, and rate policies.
- Dependencies/integration/risks: depends heavily on liblttng getter APIs from `<lttng/lttng.h>` and `lttng_strerror`; formatting logic mirrors wire/API model coverage, but several switches `abort()` or fall back to `"UNKNOWN"` if enums drift, so new ABI values require synchronized formatter updates.

## `sources/lttng-tools/src/common/ctl/memory.hpp`
- Purpose: RAII wrappers for liblttng-owned heap objects and thin container adapters for C arrays returned by control APIs.
- Important symbols: `event_rule_uptr`, `handle_uptr`, `notification_uptr`, `lttng_channel_uptr`, array wrappers `lttng_session_uptr`/`lttng_channels_uptr`; `details::c_array_storage`, `c_array_storage_operations`, `element_list`; public `session_list` and `channel_list`.
- Dependencies/integration/risks: relies on `create_deleter_class` and `random_access_container_wrapper`; comments document the important ABI distinction between freeing single `lttng_channel` via destroy function vs flat arrays via `free`; move-only storage and `shrink()` imply callers must preserve count correctness.

## `sources/lttng-tools/src/common/daemonize.cpp`
- Purpose: implements `lttng_daemonize()` by forking, creating a new session, optionally redirecting stdio to `/dev/null`, and making the parent wait until the child signals readiness through a shared completion flag.
- Important symbols: `lttng_daemonize(pid_t *child_ppid, int *completion_flag, int close_fds)`, `setsid()`, `chdir("/")`, `dup2()` to `_PATH_DEVNULL`, `waitpid(..., WNOHANG)`, `CMM_LOAD_SHARED`.
- Dependencies/integration/risks: integrates with daemon startup code that must flip `*completion_flag`; the parent busy-waits with `sleep(1)`, so readiness latency is coarse; if the child exits before signaling, parent returns error; ownership of synchronization is outside this file.

## `sources/lttng-tools/src/common/daemonize.hpp`
- Purpose: public declaration and contract for daemonization helper used by LTTng daemons.
- Important symbols: `int lttng_daemonize(pid_t *child_ppid, int *completion_flag, int close_fds);` plus comments describing parent/child handshake semantics.
- Dependencies/integration/risks: includes only `unistd.h` and common macros; API assumes caller provides shared `completion_flag` and understands that successful parent path exits the process.

## `sources/lttng-tools/src/common/defaults.cpp`
- Purpose: runtime-backed default helpers for channel subbuffer sizes and process-wide default `pthread_attr_t`.
- Important symbols: `default_get_*_subbuf_size()` all clamp compile-time defaults against runtime page size; constructor `init_default_pthread_attr()` computes stack size from `getrlimit(RLIMIT_STACK)` and `pthread_attr_getstacksize()`.
- Dependencies/integration/risks: depends on compile-time constants from `defaults.hpp`, logging macros, pthreads, and constructor/destructor attributes; constructor ordering matters and comments explicitly warn these helpers are unsafe from other constructors; stack-size logic may silently cap to hard limit after warning.

## `sources/lttng-tools/src/common/defaults.hpp`
- Purpose: central configuration header for default paths, environment variable names, socket locations, channel/timer sizes, networking defaults, and a few runtime helper declarations.
- Important symbols: many `DEFAULT_*` macros covering sessiond/consumerd/relayd paths, channel defaults, agent/logging domain names, network ports, health intervals, trace archive names, thread stack size; declarations for `default_get_*` and `default_pthread_attr()`.
- Dependencies/integration/risks: this is ABI/config glue between build-time `CONFIG_*` values and runtime code; many macros encode filesystem layout and protocol expectations, so changing them has wide behavioral impact; comments note several values must remain powers of two or be kept in sync with help/docs.

## `sources/lttng-tools/src/common/domain.cpp`
- Purpose: parsing and conversion utilities between string domain names, `lttng_domain_type`, and C++ `lttng::domain_class`.
- Important symbols: `lttng_domain_type_parse()`, `lttng_domain_type_str()`, `lttng::get_domain_class_from_lttng_domain_type()`.
- Dependencies/integration/risks: bridges CLI/config strings and internal enum model; unknown domain strings return `LTTNG_ERR_UNK`, while unsupported enum-to-`domain_class` conversion throws via `LTTNG_THROW_INVALID_ARGUMENT_ERROR`, so callers must separate recoverable parse failures from exceptional programmer errors.

## `sources/lttng-tools/src/common/domain.hpp`
- Purpose: declares `lttng::domain_class`, agent-domain classification helper, and `fmt` formatting for the C++ enum.
- Important symbols: `enum class domain_class`, `is_agent_domain()`, `formatter<lttng::domain_class>`.
- Dependencies/integration/risks: used as the higher-level typed domain abstraction above C enums; `is_agent_domain()` hardcodes which classes are agent-backed, so adding a new agent domain needs updates here and in conversion code.

## `sources/lttng-tools/src/common/dynamic-array.cpp`
- Purpose: implementation of a resizable fixed-element array and pointer-array specialization on top of `lttng_dynamic_buffer`.
- Important symbols: `lttng_dynamic_array_init`, `set_count`, `add_element`, `remove_element`, `reset`, `clear`; pointer variants suppress the base destructor temporarily to avoid double-destruction of pointed-to objects.
- Dependencies/integration/risks: generic storage primitive reused by result sets and field-value containers; removal shifts trailing elements with `memmove`; shrink/reset do not scrub old bytes, so sensitive data handling is caller responsibility.

## `sources/lttng-tools/src/common/dynamic-array.hpp`
- Purpose: public API and inline accessors for `lttng_dynamic_array` and `lttng_dynamic_pointer_array`.
- Important symbols: structs holding `lttng_dynamic_buffer`, element size, count, destructor; inline getters, pointer steal/add helpers, and removal/reset/clear declarations.
- Dependencies/integration/risks: relies on assertions instead of defensive bounds checks in element accessors; comments explicitly warn that changing count after external writes can zero data and that memory beyond logical size is invalid even if capacity exists.

## `sources/lttng-tools/src/common/dynamic-buffer.cpp`
- Purpose: growable byte-buffer implementation with power-of-two capacity growth and zero-fill on size expansion.
- Important symbols: `round_to_power_of_2()`, `lttng_dynamic_buffer_append`, `append_buffer`, `append_view`, `set_size`, `set_capacity`, `reset`, `get_capacity_left`.
- Dependencies/integration/risks: foundational storage used by serializers throughout this subset; uses `realloc` and preserves contents; shrinking size/capacity does not wipe released bytes, and append growth math assumes `_capacity >= size` invariant.

## `sources/lttng-tools/src/common/dynamic-buffer.hpp`
- Purpose: C API for mutable byte buffers used as payload/building blocks.
- Important symbols: `struct lttng_dynamic_buffer { char *data; size_t size; size_t _capacity; }` and mutator/query declarations.
- Dependencies/integration/risks: header documents key semantics: size is used length, capacity is internal-only, set-size zeroes newly acquired bytes, set-capacity is only a hint/optimization and cannot shrink below current size.

## `sources/lttng-tools/src/common/endpoint.cpp`
- Purpose: defines two global singleton `lttng_endpoint` objects for default session daemon notification and command endpoints.
- Important symbols: `lttng_session_daemon_notification_endpoint`, `lttng_session_daemon_command_endpoint`, backed by static instances with `LTTNG_ENDPOINT_TYPE_DEFAULT_SESSIOND_*`.
- Dependencies/integration/risks: this is simple global wiring for internal/public endpoint references; since pointers target translation-unit statics, identity is process-global and effectively immutable.

## `sources/lttng-tools/src/common/error-query.cpp`
- Purpose: full implementation of error-query objects/results: creation, ownership, validation of action paths, payload serialization/deserialization, accessor APIs, and MI XML output.
- Important symbols: polymorphic query structs for trigger/condition/action targets; result structs with currently implemented `COUNTER` subtype; `lttng_error_query_*_create`, `destroy`, `serialize`, `*_create_from_payload`; result-set management via `lttng_dynamic_pointer_array`.
- Dependencies/integration/risks: deeply integrated with trigger/action-path/payload/MI subsystems; payload parsing rigorously checks bounds and NUL-terminated strings; many switches `abort()` on unknown enum/subtype, so protocol/version skew is fatal rather than gracefully ignored.

## `sources/lttng-tools/src/common/error.cpp`
- Purpose: runtime logging support and human-readable mapping for `lttng_error_code`.
- Important symbols: TLS `error_log_time` and `logger_thread_name`; `log_add_time()`, `logger_set_thread_name()`, `error_get_str()`, `lttng_abort_on_error()`, and the large `lttng_error_code_str()` switch.
- Dependencies/integration/risks: backs the macros in `error.hpp`; honors `LTTNG_ABORT_ON_ERROR`; `error_get_str()` expects negative error-code convention and remaps out-of-range values to unknown; enum drift requires maintaining this exhaustive string table.

## `sources/lttng-tools/src/common/error.hpp`
- Purpose: central logging/error macro layer for stdout/stderr, verbosity gating, colored warnings/errors, `PERROR` wrappers, and fmt-backed helpers.
- Important symbols: `enum lttng_error_level`, `__lttng_print_check_opt`, `ERR/WARN/DBG/...` macros, GNU/XSI `strerror_r` handling, `LOG_FMT`/`DBG_FMT`/etc.
- Dependencies/integration/risks: depends on `_GNU_SOURCE`, TLS thread naming, formatting support, and global options like `lttng_opt_quiet`; macros capture file/line/function for non-TUI mode; formatting failures are fatal via `die_formatting_exception`, so malformed format strings abort.

## `sources/lttng-tools/src/common/evaluation.cpp`
- Purpose: base dispatch layer for serializing/deserializing `lttng_evaluation` objects associated with conditions.
- Important symbols: `lttng_evaluation_init`, `serialize`, `create_from_payload`, `get_type`, `destroy`; type dispatch covers buffer-usage, session-consumed-size, session-rotation, and event-rule-matches evaluations.
- Dependencies/integration/risks: depends on condition/evaluation subtype internals and payload views; deserialization trusts the accompanying `condition` for event-rule-matches and asserts type consistency, so caller pairing of condition and payload matters.

## `sources/lttng-tools/src/common/event-expr/event-expr.cpp`
- Purpose: creates, compares, destroys, serializes-to-bytecode, and MI-serializes event capture expressions such as payload fields, channel context fields, app context fields, and array elements.
- Important symbols: constructors `lttng_event_expr_*_create`, getters, `lttng_event_expr_is_equal`, `destroy`, recursive `event_expr_to_bytecode_recursive`, and `lttng_event_expr_mi_serialize`.
- Dependencies/integration/risks: bridges high-level capture descriptors to bytecode ops from `common/bytecode`; array-element nodes own their parent expression recursively; unsupported/unknown expression types generally `abort()`, so type coverage must stay aligned with the public enum and bytecode VM.

## `sources/lttng-tools/src/common/event-field-value.cpp`
- Purpose: tagged-union-style heap objects representing decoded event field values, including integers, enums with labels, reals, strings, arrays, and blobs.
- Important symbols: creation/destruction APIs per subtype, enum label appenders, array append/getters, blob accessors, and typed `*_get_value` functions returning status enums.
- Dependencies/integration/risks: uses dynamic pointer arrays for enum labels and array elements; arrays can contain `nullptr` to represent unavailable elements; ownership is strict and recursive, so callers must not reuse child pointers after append; type mismatches return status errors rather than coercing.

## `sources/lttng-tools/src/common/event-rule/event-rule.cpp`
- Purpose: abstract base implementation for event rules: type/domain dispatch, refcounting, validation, wire serialization, equality, hashing, MI output, and generation hooks.
- Important symbols: `lttng_event_rule_get_type/domain_type`, `init/get/put/destroy`, `serialize`, `create_from_payload`, `generate_filter_bytecode`, `generate_exclusions`, `generate_lttng_event`, `targets_agent_domain`, `type_str`, `hash`, `mi_serialize`.
- Dependencies/integration/risks: all concrete rule types plug function pointers into this interface; deserialization switch is the central protocol dispatch point; unsupported/unknown rule types log and fail or `abort()`, so adding a new rule requires wiring every dispatch table here.

## `sources/lttng-tools/src/common/event-rule/jul-logging.cpp`
- Purpose: concrete event-rule subtype for `java.util.logging` agent events, including pattern/filter/log-level management and agent-filter bytecode generation.
- Important symbols: lifecycle/dispatch functions `*_validate`, `*_serialize`, `*_is_equal`, `*_hash`, `*_generate_lttng_event`, `*_mi_serialize`; setters/getters for name pattern, filter, and log-level rule; helper `generate_agent_filter()`.
- Dependencies/integration/risks: integrates with agent-side filtering by rewriting user filter + logger name + JUL log-level rule into an internal filter string and compiling it with `run_as_generate_filter_bytecode`; pattern is normalized as a glob and defaults to `"*"`; empty filter strings are rejected, and internal filter state is mutable cached state on the rule object.

## `sources/lttng-tools/src/common/event-rule/kernel-kprobe.cpp`
- Purpose: concrete kernel kprobe event-rule implementation backed by a probe location object and optional instrumentation-site mode.
- Important symbols: validation/serialization/equality/hash/MI functions; `lttng_event_rule_kernel_kprobe_create`, `create_from_payload`, `get_location`, `set/get_event_name`, `set/get_instrumentation_site`; helper `set_event_rule_event_name_from_location()` synthesizes default event names from symbol+offset or address.
- Dependencies/integration/risks: integrates with `lttng_kernel_probe_location` serialization and `lttng_event` generation; filter/exclusion support is intentionally absent; payload parsing validates instrumentation-site enum values; name truncation when generating legacy `lttng_event` is logged and treated as failure.

## `sources/lttng-tools/src/common/event-rule/kernel-syscall.cpp`
- Purpose: concrete kernel syscall event-rule implementation with name pattern, optional filter expression, and emission-site selection (`entry`, `exit`, or both).
- Important symbols: creation/validation/serialization/equality/hash/MI/generate-event functions; setters/getters for pattern and filter; `lttng_event_rule_kernel_syscall_get_emission_site()` and `_emission_site_str()`.
- Dependencies/integration/risks: uses `run_as_generate_filter_bytecode` to compile only the user filter, unlike agent rules that synthesize an internal filter; pattern defaults to `"*"` and is glob-normalized; emission site is serialized as raw enum value and must stay in sync across protocol endpoints.
