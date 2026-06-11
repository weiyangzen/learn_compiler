## `sources/lttng-tools/src/bin/lttng/commands/set_session.cpp`
- Implements `lttng set-session`: validates a session name, confirms it exists via `lttng_list_sessions()`, then persists it through `config_init()` so later commands can use it as the implicit default.
- Key symbols are `set_session()`, `cmd_set_session()`, and `mi_print()`. Dependencies are the CLI framework in `command.hpp`, config helpers, liblttng session enumeration, and MI XML helpers in `common/mi-lttng.hpp`.
- Integration role is small but central: it updates the CLI-side default-session state consumed by `get_session_name()` in other commands. Risk points are the global `writer`, the full session-list scan for membership, and the fact that success depends on both control-plane state and writable config storage.

## `sources/lttng-tools/src/bin/lttng/commands/snapshot.cpp`
- Implements the multi-action `lttng snapshot` command family: `add-output`, `del-output`, `list-output`, and `record`, with shared option parsing and optional MI emission.
- Important symbols are `create_output_from_args()`, `list_output()`, `add_output()`, `del_output()`, `record()`, `handle_command()`, and the `actions[]` dispatch table. It depends on liblttng snapshot APIs, `utils_parse_size_suffix()`, default-session lookup, and MI writers.
- This file is the CLI adapter between snapshot-related user syntax and snapshot output objects. Study the error normalization in `handle_command()` carefully: subcommands return a mix of `cmd_error_code` and negative `lttng_error_code`, and special cases like `-LTTNG_ERR_SNAPSHOT_NODATA` are intentionally downgraded for user UX.

## `sources/lttng-tools/src/bin/lttng/commands/start.cpp`
- Implements `lttng start`, including single-session, glob, and `--all` modes, plus a preflight warning about insufficient shared-memory backing for UST-like domains.
- Core symbols are `estimate_session_minimum_shm_size()`, `warn_on_small_client_shm()`, `start_tracing(const char *)`, `start_tracing(const session_spec&)`, and `cmd_start()`. Dependencies include CLI session enumeration in `utils.cpp`, liblttng control APIs, `statvfs`/`shm_open`, and MI output helpers.
- Integration role is broader than a thin wrapper: it combines session selection, runtime diagnostics, start execution, and MI reporting. Risk/study areas are exception-based error flow, the heuristic nature of SHM estimation, and domain filtering that skips unsupported domains rather than failing.

## `sources/lttng-tools/src/bin/lttng/commands/status.cpp`
- Implements `lttng status` as a compatibility/front-end command that forwards to `cmd_list()` using the current default session and a filtered option set.
- The main symbol is `status()`, which constructs a synthetic `argv` vector containing `list`, the session name, and any domain/display flags. Dependencies are default-session lookup, `cmd_list()`, and `popt`.
- Integration-wise, this command is mostly argument translation rather than independent logic. The main risk is drift: if `list` semantics or accepted flags change, this shim must stay synchronized.

## `sources/lttng-tools/src/bin/lttng/commands/stop.cpp`
- Implements `lttng stop`, supporting direct session names, glob/all selection, optional non-waiting stop behavior, and MI output.
- Key symbols are `stop_tracing(const char *)`, which invokes `lttng_stop_tracing_no_wait()` and optionally polls `lttng_data_pending()`, and `stop_tracing(const session_spec&)`, which iterates matching sessions. Dependencies include session listing helpers, liblttng control APIs, and `print_session_stats()` from `utils.cpp`.
- Its integration role mirrors `start.cpp` but with extra drain/wait logic. Study the polling loop and status mapping closely: the command treats some control errors as recoverable when using glob/all, but fatal sessiond loss stops the whole operation.

## `sources/lttng-tools/src/bin/lttng/commands/track-untrack.cpp`
- Implements both `lttng track` and `lttng untrack` over process-attribute trackers for kernel and UST domains, including `pid/vpid/uid/vuid/gid/vgid` and `--all`.
- Important symbols are `process_attr_command_args`, `ust_process_attr_supported()`, `run_command_all()`, `run_command_string()`, `run_command()`, and `cmd_track_untrack()`. Dependencies include tracker handle APIs from liblttng, dynamic pointer arrays, MI serialization, and domain validation utilities.
- Integration role is substantial: it parses multi-tracker requests, rewrites unsupported UST attributes for compatibility, and applies per-value tracker operations. Risks/study notes: mixed numeric/string parsing, stateful tracker policy switching to `INCLUDE_SET`, and MI success emission per value can make partial-failure behavior subtle.

## `sources/lttng-tools/src/bin/lttng/commands/version.cpp`
- Implements `lttng version`, with both rich TUI-style output and MI XML output.
- Key symbols are `get_wrap_width()`, `wrap_text()`, `create_version()`, `print_mi()`, and `cmd_version()`. Dependencies include generated version macros, `version-git.hpp`, MI helpers, and `common/mint.hpp` for styled terminal output.
- Integration role is presentation-focused: it packages build/version metadata for humans or tooling. The main study point is the separation between data population (`create_version`) and rendering; risk is low, though `wrap_text()` is a simple word wrapper rather than a general formatter.

## `sources/lttng-tools/src/bin/lttng/commands/view.cpp`
- Implements `lttng view`, resolving either a session-backed trace path or a user-provided path, then delegating to `spawn_viewer()`.
- Important symbols are `build_live_path()`, `view_trace()`, and `cmd_view()`. Dependencies are session enumeration via liblttng, hostname lookup, the viewer spawner in `common/spawn-viewer.hpp`, and basic UID/GID checks.
- Integration role is a launcher around trace consumption rather than trace control. Risks include live/non-live branching based on `live_timer_interval`, dependence on session daemon state for session-backed paths, and intentionally disabled MI support.

## `sources/lttng-tools/src/bin/lttng/conf.cpp`
- Provides the `.lttngrc` configuration file implementation used to remember the default session name between CLI invocations.
- Key symbols are `get_config_file_path()`, `read_session_name_from_config()`, `create_config_file()`, `write_config()`, `config_init()`, and the two read helpers. Dependencies are C++ streams, `utils_get_home_dir()`, and `common/format.hpp`.
- Integration role is foundational for implicit-session behavior across commands. Risks/study notes: the format is intentionally minimal (`session=<name>`), `config_exists()` accepts both files and directories, and `config_init()` appends rather than rewriting structured state, so format evolution is constrained.

## `sources/lttng-tools/src/bin/lttng/conf.hpp`
- Declares the CLI config API and fixes `CONFIG_FILENAME` as `.lttngrc`.
- Important exported functions are `config_destroy*`, `config_exists`, `config_init`, `config_add_session_name`, and the two session-name readers.
- Integration role is simple but wide: many commands indirectly depend on these functions through `utils.cpp`. Notable study point: `config_init`’s declaration names its parameter `path`, but the implementation uses it as a session name.

## `sources/lttng-tools/src/bin/lttng/exception.cpp`
- Defines CLI-specific exception types layered on top of `lttng::runtime_error`.
- Symbols are `no_default_session_error`, `invalid_usage_error`, and `show_help_failure`; `no_default_session_error` embeds the home-directory-based `.lttngrc` path in the message.
- Integration role is error-transport for newer C++ command paths such as session lookup and help dispatch. Risk is low; the main note is that user-visible text is constructed here, not at catch sites.

## `sources/lttng-tools/src/bin/lttng/exception.hpp`
- Declares CLI exception classes and convenience throw macros carrying `LTTNG_SOURCE_LOCATION()`.
- Key items are `LTTNG_THROW_CLI_NO_DEFAULT_SESSION`, `LTTNG_THROW_CLI_INVALID_USAGE`, and `LTTNG_THROW_CLI_SHOW_HELP_FAIL`, plus the three exception class declarations.
- Integration role is to standardize exception throwing across the CLI codebase. Study note: it couples CLI error handling to the shared exception infrastructure in `common/exception.hpp`.

## `sources/lttng-tools/src/bin/lttng/loglevel.cpp`
- Implements bidirectional name/value conversion and range parsing for generic LTTng, Log4j, Log4j2, JUL, and Python loglevels.
- Important symbols are the static name/value tables, `lookup_value_from_name()`, `loglevel_parse_range_string_common()`, the per-domain `*_name_to_value` and `*_parse_range_string` functions, and the reverse `*_value_to_name` helpers. Dependencies are mostly enum definitions from `lttng/lttng.h` and `ARRAY_SIZE`.
- Integration role is shared parsing logic for event-rule and logging-domain commands. Risks/study notes: matching is case-insensitive for direct lookup but range parsing uses prefix/exact checks with slightly different rules, and there is a visible typo entry `"PYTNON_DEBUG"` in the Python table.

## `sources/lttng-tools/src/bin/lttng/loglevel.hpp`
- Declares the loglevel conversion/parsing API for all supported logging domains.
- Important surface area is the per-domain `name_to_value`, `parse_range_string`, and `value_to_name` functions.
- Integration role is purely interface-level; callers use it to convert CLI strings into ABI-facing enum values. Study note: the API consistently returns `bool` for range parsing and `int` for single-name conversion.

## `sources/lttng-tools/src/bin/lttng/lttng.cpp`
- This is the CLI entry point: it parses top-level options, selects a subcommand, handles global MI/verbosity/sessiond options, and wraps execution in broad exception handling.
- Central symbols are `commands[]`, `handle_command()`, `parse_args()`, `_main()`, and `main()`. Dependencies include getopt, liblttng global option setters, the many `cmd_*` entry points, and optional client self-instrumentation tracepoint loading.
- Integration role is the root dispatcher for the whole `lttng` executable. Study the return-code normalization carefully: command handlers return mixed `CMD_*` values and negative LTTng codes, and `parse_args()` maps them into process exit codes and user messages.

## `sources/lttng-tools/src/bin/lttng/uprobe.cpp`
- Parses `--userspace-probe` style descriptions into `lttng_userspace_probe_location` objects, supporting ELF function lookups and SDT tracepoints.
- Key symbols are `walk_command_search_path()`, `warn_userspace_probe_syntax()`, and `parse_userspace_probe_opts()`. Dependencies include secure PATH lookup, path expansion helpers, string splitting/unescaping utilities, filesystem checks, and liblttng userspace probe location APIs.
- Integration role is ABI-relevant: it translates user strings into structured probe-location objects consumed by event rule creation. Risks/study notes: unsupported address/symbol+offset syntax is rejected explicitly, PATH walking trusts regular files/symlinks, and token-count-driven grammar is intentionally strict.

## `sources/lttng-tools/src/bin/lttng/uprobe.hpp`
- Declares the userspace-probe parser entry point and forward-declares `lttng_userspace_probe_location`.
- The main exported symbol is `parse_userspace_probe_opts()`.
- Integration role is a narrow helper interface for command-side event/probe configuration. ABI note: ownership of the returned probe-location object is transferred to the caller.

## `sources/lttng-tools/src/bin/lttng/utils.cpp`
- Collects shared CLI helpers: default-session lookup, option/command listing, count-order bit helpers, relayd spawning/checking, domain validation, session stats reporting, help display, archive-location printing, session selection, and kernel-tracer status reporting.
- Important symbols include `get_session_name*()`, `list_commands()`, `list_cmd_options*()`, `get_count_order_*()`, `spawn_relayd()`, `check_relayd()`, `print_session_stats()/get_session_stats_str()`, `show_cmd_help()`, `print_trace_archive_location()`, `lttng::cli::list_sessions()`, and `print_kernel_tracer_status_error()`. Dependencies span config helpers, liblttng control APIs, sockets, `fnmatch`, and shared exception wrappers.
- Integration role is very broad: many command files rely on this for default-session semantics and multi-session selection. Risks/study notes: session-stat collection walks sessions/domains/channels live against the daemon, and `list_sessions()` mixes exception-based and legacy return-code styles.

## `sources/lttng-tools/src/bin/lttng/utils.hpp`
- Declares the shared CLI utility surface and the `lttng::cli::session_spec` selector type.
- Key exports are the session lookup helpers, command/option listing, count-order helpers, relayd/session stats helpers, archive-location printing, and `lttng::cli::list_sessions()`.
- Integration role is interface glue between many command translation units. Study note: `session_spec` is the common abstraction enabling `NAME`, glob, and `ALL` behaviors in both `start` and `stop`.

## `sources/lttng-tools/src/common/Makefile.am`
- Defines the build structure for `src/common`, including internal static convenience libraries, conditional source inclusion, generated parser/lexer rules, and XML/schema distribution.
- Important configuration symbols are the many `noinst_LTLIBRARIES`, source lists like `libcommon_lgpl_la_SOURCES`, feature guards such as `IS_LINUX`, `HAVE_ELF_H`, `BUILD_LIB_*`, and generated-source rules for Flex/Bison. It also isolates `version-git.cpp` in `libversion-git.la` to reduce rebuild churn.
- Integration role is build orchestration for most reusable common code used by the CLI and libraries. Study points are the licensing split (`libcommon-lgpl` vs `libcommon-gpl`), generated parser failure stubs when tools are missing, and schema copying in out-of-tree builds.

## `sources/lttng-tools/src/common/actions/action.cpp`
- Implements the base `lttng_action` object model: type tagging, refcounting, validation, serialization, deserialization dispatch, equality, execution counters, error-query result aggregation, and MI serialization.
- Central symbols are `lttng_action_init()`, `lttng_action_get/put/destroy()`, `lttng_action_serialize()`, `lttng_action_create_from_payload()`, `lttng_action_should_execute()`, and `lttng_action_mi_serialize()`. Dependencies include URCU refcounting, dynamic payload buffers, action subtype create functions, error-query objects, and MI writers.
- Integration role is the common ABI/runtime backbone for trigger actions. Risks/study notes: subtype dispatch is enum-driven and must stay synchronized with serialized formats, and MI serialization has special recursion handling for action lists.

## `sources/lttng-tools/src/common/actions/list.cpp`
- Implements `LTTNG_ACTION_TYPE_LIST`, a composite action containing an ordered sequence of child actions.
- Key symbols are the internal `lttng_action_list` struct, `lttng_action_list_create_from_payload()`, `lttng_action_list_mi_serialize()`, `lttng_action_list_add_action()`, and accessors like `get_count()` / `get_at_index()`. Dependencies include dynamic pointer arrays, payload views, base action serialization, and MI writers.
- Integration role is to support trigger actions that fan out into multiple non-list actions. Study notes: nested lists are deliberately rejected to avoid cycles/complexity, and MI serialization reuses a mutable action-path stack for error-query addressing.

## `sources/lttng-tools/src/common/actions/notify.cpp`
- Implements the `notify` action subtype, whose main payload is a rate policy.
- Important symbols are `lttng_action_notify_create()`, `*_serialize()`, `*_create_from_payload()`, `set/get_rate_policy()`, and `lttng_action_notify_mi_serialize()`. Dependencies are the base action framework, rate-policy serialization/copy helpers, and MI output.
- Integration role is the simplest concrete action and a good reference for the action subtype pattern. Risk is low; the main study point is that notify relies entirely on the rate-policy object for configurable behavior.

## `sources/lttng-tools/src/common/actions/path.cpp`
- Implements `lttng_action_path`, a small serializable object representing indexes into nested action lists for error-query addressing.
- Key symbols are `lttng_action_path_create()`, `get_index_count()`, `get_index_at_index()`, `copy()`, `create_from_payload()`, and `serialize()`. Dependencies are the dynamic array and payload helpers.
- Integration role is internal plumbing for error reporting and MI serialization of nested actions. Study note: a zero-length path is meaningful and represents a trigger with a single non-list action.

## `sources/lttng-tools/src/common/actions/rate-policy.cpp`
- Implements rate-policy objects shared by actions, currently `EVERY_N` and `ONCE_AFTER_N`, including creation, copy, serialization, equality, execution decision logic, and MI output.
- Important symbols are `lttng_rate_policy_*_create()`, `lttng_rate_policy_create_from_payload()`, `lttng_rate_policy_should_execute()`, and the subtype-specific serializers/equality functions. Dependencies are dynamic payload/buffer helpers and MI writers.
- Integration role is behavioral gating for action execution in triggers. Study points: serialized form is subtype-tagged, `interval/threshold == 0` is rejected up front, and execution semantics use the caller-maintained request counter exactly as-is.

## `sources/lttng-tools/src/common/actions/rotate-session.cpp`
- Implements the `rotate-session` action subtype: it stores a target session name and a rate policy.
- Key symbols are `lttng_action_rotate_session_create()`, `set/get_session_name()`, `set/get_rate_policy()`, `*_serialize()`, and `*_create_from_payload()`. Dependencies are the base action framework, rate-policy helpers, and MI output.
- Integration role is a trigger action that requests trace rotation on a named session. Study note: validation requires a non-empty session name, and default construction installs an `every_n(1)` policy.

## `sources/lttng-tools/src/common/actions/snapshot-session.cpp`
- Implements the `snapshot-session` action subtype with a mandatory session name, optional custom `lttng_snapshot_output`, and a rate policy.
- Core symbols are `lttng_action_snapshot_session_create()`, `set/get_session_name()`, `set/get_output()`, `set/get_rate_policy()`, and the serialization/deserialization paths that track variable-length embedded objects. Dependencies include snapshot object serialization, payload views, the base action layer, and MI writers.
- Integration role is richer than the other session actions because it embeds another structured object. Risks/study notes: deserialization is length-driven and sensitive to header correctness, and output ownership is transferred directly into the action.

## `sources/lttng-tools/src/common/actions/start-session.cpp`
- Implements the `start-session` action subtype, storing a session name plus rate policy.
- Important symbols are `lttng_action_start_session_create()`, `set/get_session_name()`, `set/get_rate_policy()`, and the subtype’s serialize/deserialize/MI functions. Dependencies are the base action framework and rate-policy helpers.
- Integration role is the trigger-action counterpart of the CLI `start` command. Study note: construction again defaults to `every_n(1)`, making rate limiting opt-in rather than required.

## `sources/lttng-tools/src/common/actions/stop-session.cpp`
- Implements the `stop-session` action subtype with the same structural pattern as `start-session`.
- Key symbols are `lttng_action_stop_session_create()`, `set/get_session_name()`, `set/get_rate_policy()`, and the subtype-specific serialization/deserialization paths. Dependencies are the base action and rate-policy layers plus MI support.
- Integration role is the trigger-action counterpart of session stopping. One notable risk is visible in MI serialization: it opens `mi_lttng_element_action_start_session` instead of a stop-specific element, which looks like a likely reporting bug.

## `sources/lttng-tools/src/common/align.hpp`
- Provides low-level alignment macros for ceil/floor alignment and offset-to-alignment calculations.
- Important macros are `lttng_align_ceil`, `lttng_align_floor`, `lttng_offset_align`, and `lttng_offset_align_floor`; they rely on power-of-two alignment and `LTTNG_BUILD_RUNTIME_BUG_ON`.
- Integration role is generic binary-layout support for low-level/common code. Study note: these are ABI-sensitive utilities, so callers must respect the power-of-two precondition to avoid undefined alignment math.
