## `sources/babeltrace/src/cli/babeltrace2-cfg-cli-args-connect.c`
Purpose: parses `--connect` CLI arguments into `bt_config_connection` objects and validates the resulting run-graph wiring before execution.

Important symbols/configuration: `cfg_connection_from_arg()` is the core parser for `UPSTREAM[.PORT]:DOWNSTREAM[.PORT]`; `validate_port_glob()` reserves `?` and `[` unless escaped; `normalize_glob_pattern()` canonicalizes `*`; `validate_connections()` chains endpoint existence, direction, connectivity, duplicate, and cycle checks.

Dependencies/integration/risk/study notes: depends on `bt_config`, `bt_config_component`, GLib `GPtrArray`/`GString`, and `bt_value` maps as set-like containers; integrates directly with `bt_config_cli_args_create_connections()` in CLI parsing; risks include recursive cycle detection cost on large graphs, hard requirement that every component be named/printable, and parser behavior being tightly coupled to escape handling in `bt_common_string_until()`.

## `sources/babeltrace/src/cli/babeltrace2-cfg-cli-args-connect.h`
Purpose: public declaration surface for CLI connection creation.

Important symbols/configuration: exports `bt_config_cli_args_create_connections(struct bt_config *, const bt_value *connection_args, char *error_buf, size_t error_buf_size)`.

Dependencies/integration/risk/study notes: depends on `babeltrace2-cfg.h` and Babeltrace value types; integration point is the `run` parser; thin header, so behavioral study belongs in the `.c` file.

## `sources/babeltrace/src/cli/babeltrace2-cfg-cli-args-default.c`
Purpose: small wrapper providing default CLI parsing behavior for the main executable.

Important symbols/configuration: `bt_config_cli_args_create_with_default()` forwards to `bt_config_cli_args_create()` with both omit flags set to `false` and no initial plugin paths.

Dependencies/integration/risk/study notes: integrates `main()` with the general parser; no logic beyond default policy selection, so risk is only if callers assume different plugin-path defaults.

## `sources/babeltrace/src/cli/babeltrace2-cfg-cli-args-default.h`
Purpose: declaration of the default CLI-config builder used by the executable.

Important symbols/configuration: exposes `bt_config_cli_args_create_with_default()` and its `bt_interrupter` dependency.

Dependencies/integration/risk/study notes: couples the CLI entrypoint to config creation without exposing lower-level flags; minimal ABI surface.

## `sources/babeltrace/src/cli/babeltrace2-cfg-cli-args.c`
Purpose: central CLI parser and command-to-configuration translator for `convert`, `run`, `query`, `help`, and `list-plugins`.

Important symbols/configuration: `plugin_comp_cls_names()` parses `[NAME:]TYPE.PLUGIN.CLS`; `bt_config_*_create()` builds per-command configs; `names_from_arg()`/`fields_from_arg()` parse legacy text-sink shorthands; `parse_next_item()` wraps `argpar`; `bt_config_run_from_args()` parses explicit graph construction; `bt_config_convert_from_args()` rewrites legacy/implicit convert syntax into synthesized `run` arguments and components, including auto-discovery, implicit muxer/trimmer/debug-info/sinks, `--run-args`, and LTTng-live/CTF metadata special cases; `bt_config_cli_args_create()` handles top-level options, command dispatch, log-level defaults, and plugin-path assembly.

Dependencies/integration/risk/study notes: depends heavily on `argpar`, `bt_value`, parameter parsing, plugin-loading helpers, auto-discovery, and log-level helpers; it is the CLI’s semantic hub and feeds all later execution paths via `bt_config`; main risks are complexity and statefulness in convert’s two-pass parsing, implicit component naming/ordering rules, duplicated option semantics between top-level and convert, and many memory/error paths that must stay synchronized with GLib/Babeltrace ownership rules.

## `sources/babeltrace/src/cli/babeltrace2-cfg-cli-args.h`
Purpose: public API and status codes for building `bt_config` from CLI arguments.

Important symbols/configuration: `enum bt_config_cli_args_status` distinguishes success, hard parse failure, and info-only exits; `bt_config_cli_args_create()` accepts omit flags, initial plugin paths, and an interrupter.

Dependencies/integration/risk/study notes: central contract between `main()` and parsing code; the explicit `INFO_ONLY` state is important because help/version paths are not errors and do not produce configs.

## `sources/babeltrace/src/cli/babeltrace2-cfg.c`
Purpose: shared helpers for config object support outside the main parser.

Important symbols/configuration: `bt_config_append_plugin_paths()` tokenizes platform-specific plugin-path lists into a `bt_value` array; `bt_config_connection_destroy()` releases all `GString` members of a connection.

Dependencies/integration/risk/study notes: relies on `bt_common_append_plugin_path_dirs()` and GLib containers; integration is broad because plugin path accumulation and connection cleanup are used across parsing and teardown; low algorithmic risk, but ownership discipline matters.

## `sources/babeltrace/src/cli/babeltrace2-cfg.h`
Purpose: defines the in-memory CLI configuration model consumed by the executable.

Important symbols/configuration: `enum bt_config_command`; `struct bt_config_component` stores component class identity, params, instance name, and log level; `struct bt_config_connection` stores endpoint names, port globs, and original arg; `struct bt_config` carries global plugin paths plus command-specific unions for run/help/query/print modes; `bt_config_get_component()` returns a refcounted array element.

Dependencies/integration/risk/study notes: depends on `bt_object`, GLib, and Babeltrace value/component-class types; this is the ABI between parsing and execution; study ownership carefully because arrays own objects via destroy callbacks while helper accessors increment refs.

## `sources/babeltrace/src/cli/babeltrace2-log-level.c`
Purpose: resolves effective CLI/library/module log levels from CLI defaults plus environment variables.

Important symbols/configuration: `set_auto_log_levels()` honors `BABELTRACE_DEBUG`, `BABELTRACE_VERBOSE`, `LIBBABELTRACE2_INIT_LOG_LEVEL`, `BABELTRACE_CLI_LOG_LEVEL`, and a fixed list of module env vars; default level is `BT_LOG_WARNING`.

Dependencies/integration/risk/study notes: integrates parsing with runtime logging and indirectly with library/plugin diagnostics; risk is global process-wide side effects via `bt_logging_set_global_level()` and `g_setenv()`, which can surprise embedded or multi-phase callers.

## `sources/babeltrace/src/cli/babeltrace2-log-level.h`
Purpose: small log-level utility header for the CLI.

Important symbols/configuration: defines `ENV_BABELTRACE_CLI_LOG_LEVEL`, inline `logging_level_min()`, and declares `set_auto_log_levels()`.

Dependencies/integration/risk/study notes: used broadly by parser and main execution; `logging_level_min()` treats `-1` as “unset”, which is central to how top-level and command-level verbosity options compose.

## `sources/babeltrace/src/cli/babeltrace2-plugins.c`
Purpose: loads static and dynamic plugins once and maintains a global registry for lookup by name or index.

Important symbols/configuration: global `loaded_plugins`; `init_loaded_plugins()`/`fini_loaded_plugins()` manage lifecycle; `borrow_loaded_plugin_by_name()` performs name-based lookup; `load_static_plugins()` and `load_dynamic_plugins()` populate the registry; `add_to_loaded_plugins()` deduplicates by plugin name, preferring first-loaded static plugins; `require_loaded_plugins()` caches first-load success/failure.

Dependencies/integration/risk/study notes: depends on Babeltrace plugin discovery APIs and GLib arrays; used by CLI command execution, auto-discovery, and component-class lookup; risks include global singleton state, duplicate-name shadowing, and cached failure/success behavior that assumes single-process initialization semantics.

## `sources/babeltrace/src/cli/babeltrace2-plugins.h`
Purpose: declaration surface for global plugin-registry operations.

Important symbols/configuration: exposes lifecycle, lazy loading, and borrowing functions for plugins and plugin arrays.

Dependencies/integration/risk/study notes: defines the boundary between parser/executor code and plugin-loader internals; callers must respect borrowed-pointer lifetime relative to global registry lifetime.

## `sources/babeltrace/src/cli/babeltrace2-query.c`
Purpose: wraps Babeltrace query execution with CLI-specific logging, retry, interruption, and fail-reason reporting.

Important symbols/configuration: `cli_query()` creates a `bt_query_executor`, sets logging level, optionally installs an interrupter, retries on `BT_QUERY_EXECUTOR_QUERY_STATUS_AGAIN` with fixed 100 ms sleep, and maps status to human-readable fail reasons.

Dependencies/integration/risk/study notes: used by query command and runtime helpers like CTF metadata / LTTng-live session listing; main risks are polling-based retry behavior and the narrow status mapping, but control flow is clear and localized.

## `sources/babeltrace/src/cli/babeltrace2-query.h`
Purpose: declaration of the CLI query helper.

Important symbols/configuration: exports `cli_query()` with explicit log level, interrupter, result, and fail-reason outputs.

Dependencies/integration/risk/study notes: small boundary header; behavior and retry policy live entirely in the implementation.

## `sources/babeltrace/src/cli/babeltrace2.c`
Purpose: main executable implementation: signal handling, command dispatch, config printing, plugin/class lookup, query-based helper commands, graph creation, port auto-connection, stream-intersection support, graph run loop, and final error presentation.

Important symbols/configuration: `main()` wires `bt_config_cli_args_create_with_default()` to command execution; `find_*_component_class()` resolves component classes from loaded plugins; `print_value*()` pretty-prints `bt_value` trees with stable map-key ordering; `cmd_query()`, `cmd_help()`, `cmd_list_plugins()`, `cmd_print_ctf_metadata()`, and `cmd_print_lttng_live_sessions()` implement non-run commands; `cmd_run_ctx` holds graph, component maps, and optional stream-intersection data; `cmd_run_ctx_connect_*()` realizes parsed connection specs and can inject per-port `utils.trimmer` filters for stream intersection; `get_greatest_operative_mip_version()` computes graph MIP compatibility before graph creation; `cmd_run()` builds components, connects ports, and loops on `bt_graph_run()` handling `AGAIN` and interruption.

Dependencies/integration/risk/study notes: this is the execution hub above config parsing and below libbabeltrace; depends on global plugin registry, query helper, signal-driven interrupter, and many core Babeltrace graph/query APIs; biggest risks are complexity in dynamic port connection and trimmer insertion, reliance on query result schemas like `babeltrace.trace-infos`, global mutable state (`the_interrupter`, plugin registry, CLI log level), and many ownership-sensitive borrowed/refcounted object transitions.

## `sources/babeltrace/src/cli/logging.cpp`
Purpose: defines the CLI log-level storage symbol for the logging subsystem.

Important symbols/configuration: `BT_LOG_INIT_LOG_LEVEL(bt_cli_log_level, "BABELTRACE_CLI_LOG_LEVEL")` instantiates the global log-level variable tied to the CLI env var.

Dependencies/integration/risk/study notes: tiny C++ translation unit required by the logging macro framework; integration is low-level but necessary for all `BT_LOG_*` usage in CLI code.

## `sources/babeltrace/src/cli/logging.h`
Purpose: CLI-local logging facade adding error-cause accumulation on top of base logging macros.

Important symbols/configuration: exposes `bt_cli_log_level`; `BT_CLI_LOG_AND_APPEND`, `BT_CLI_LOGE_APPEND_CAUSE`, and `BT_CLI_LOGW_APPEND_CAUSE` both log and append to the current thread’s Babeltrace error object.

Dependencies/integration/risk/study notes: used throughout CLI parsing/execution; important study point is that user-facing errors are intentionally composed through thread-local error causes, not only stderr logging.

## `sources/babeltrace/src/clock-correlation-validator/clock-correlation-validator.cpp`
Purpose: C/C++ bridge implementation of a validator that enforces cross-message clock-class correlatability rules, parameterized by graph MIP version.

Important symbols/configuration: helper predicates `clockClassHasKnownAndComparableIdentity()` and `clockClassHasKnownAndComparableOrigin()` switch behavior between MIP 0 (`uuid`, Unix epoch) and later MIPs (`name`+`uid`, known origin); `ClockCorrelationValidator::_validate()` updates or checks expectation state across `StreamBeginning` and `MessageIteratorInactivity` messages; C wrappers expose create/validate/destroy and translate `ClockCorrelationError` into C enum outputs plus optional actual/reference clock-class pointers.

Dependencies/integration/risk/study notes: depends on C++ `bt2` wrappers and the public C header; integration role is a reusable validator with a C ABI front; risk centers on strict state-machine behavior and the assumption that only two message types matter, with other types ignored by the public `validate()` wrapper.

## `sources/babeltrace/src/clock-correlation-validator/clock-correlation-validator.h`
Purpose: public C API for the clock-correlation validator component.

Important symbols/configuration: opaque `bt_clock_correlation_validator`; `enum bt_clock_correlation_validator_error_type` enumerates precise mismatch cases; exported create/validate/destroy functions use `BT_NOEXCEPT`.

Dependencies/integration/risk/study notes: ABI-facing header bridging C callers to a C++ implementation; error enum is detailed enough for diagnostics without exposing implementation classes.

## `sources/babeltrace/src/clock-correlation-validator/clock-correlation-validator.hpp`
Purpose: internal C++ types backing the public validator API.

Important symbols/configuration: `ClockCorrelationError` stores error type plus optional actual/reference clock classes and stream class; `ClockCorrelationValidator` maintains `PropsExpectation` state and a strong shared reference `_mRefClockClass` so pointer identity remains meaningful across validation.

Dependencies/integration/risk/study notes: depends on `bt2` wrapper types and the public C enum values; core design point is stateful validation over a sequence, not stateless per-message checking.

## `sources/babeltrace/src/common/align.h`
Purpose: low-level alignment macros for C code.

Important symbols/configuration: `BT_ALIGN(x, a)` rounds up to the next power-of-two multiple; `BT_ALIGN_FLOOR(x, a)` rounds down; both rely on mask helpers and require `a > 0` and power-of-two alignment.

Dependencies/integration/risk/study notes: standalone macro utility with deprecation note favoring `bt2c::align()` in new C++; risk is classic macro/precondition misuse, especially if callers pass non-power-of-two alignments or expressions with side effects.

## `sources/babeltrace/src/common/assert.c`
Purpose: runtime assertion failure handler with colored, highly visible diagnostics followed by process abort.

Important symbols/configuration: `bt_common_assert_failed()` prints file, line, function, and assertion text using `bt_common_color_*()` helpers, then calls `bt_common_abort()`.

Dependencies/integration/risk/study notes: supports the project’s `BT_ASSERT` infrastructure; integration is foundational across C codepaths; behavior is intentionally fatal and user-visible, so it is debugging/consistency machinery rather than recoverable error handling.
