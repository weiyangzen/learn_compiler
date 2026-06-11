## `sources/lttng-tools/src/bin/lttng/commands/list-human.cpp`
Purpose: new human-readable backend for `lttng list`, building an in-memory presentation tree and rendering styled, optionally truncated terminal output for sessions, domains, channels, event rules, instrumentation points, trackers, and memory usage.

Important symbols/configuration:
- `term_columns()` caches terminal width via `ioctl(TIOCGWINSZ)`; fallback is effectively “no wrapping”.
- Presentation model: abstract `node`, plus `property_set_node`, `block_node`, `group_node`.
- Value formatting hierarchy: `property_value` and concrete `raw/string/literal_string/size/period/count` implementations.
- `renderer` handles indentation, bullets, ANSI-aware truncation, UTF-8 width approximation, compact vs breathe style, and tag rendering.
- Data builders map wrapper objects to nodes: `node_from_session`, `node_from_domain`, `node_from_event_record_channel`, `node_from_event_rule`, PID-grouped instrumentation helpers, process filter helpers, memory-usage helpers.
- `list_human(const list_cmd_config&)` is the entry point and switches between “list sessions” and “list available instrumentation points” modes.

Dependencies:
- Heavy use of `lttng::cli` wrapper types from `list-wrappers.hpp`.
- Formatting/styling helpers from `common/format.hpp`, `common/mint.hpp`, `common/utils.hpp`, `common/mi-lttng.hpp`, `common/time.hpp`.
- LTTng enums/API headers such as `lttng/channel.h`, `lttng/domain.h`, `lttng/stream-info.h`.

Integration role:
- Consumes parsed `list_cmd_config` from `list.cpp`.
- Replaces legacy text formatting with a structured renderer while preserving CLI feature coverage: fields, filters, exclusions, tracker policies, session rotation schedules, memory usage, channel statistics, and Java/Python agent domains.

Risks:
- `_truncate_line()` assumes `line[byte_pos + 1]` is valid when `line[byte_pos] == '\033'`; malformed escape sequences could misbehave.
- UTF-8 width logic counts code points, not display width; wide glyphs/combining marks can misalign or truncate oddly.
- Uses many `std::abort()` branches for unexpected enum values/types, so API evolution can hard-fail the CLI.
- `process_filter_node_from_domain()` treats empty include sets as “allow none”; correct if API semantics match, but worth confirming.
- Memory-usage bar layout depends on hard-coded widths (`72`, `25`, indentation constants), so future format changes can break alignment.

Study notes:
- The file is best read as two layers: a generic render tree and LTTng-specific tree builders.
- The wrappers provide stable, exception-based snapshots; this file mostly translates those snapshots into readable text.
- Agent domains differ from kernel/UST domains: Java/Python event rules are domain-level, not channel-level.

## `sources/lttng-tools/src/bin/lttng/commands/list-human.hpp`
Purpose: declaration point for the human-readable `list` backend.

Important symbols/configuration:
- `void list_human(const list_cmd_config& config);`

Dependencies:
- Includes `list-common.hpp` for `list_cmd_config`.

Integration role:
- Used by `list.cpp` to dispatch non-MI, non-legacy `list` output.

Risks:
- Minimal; interface stability depends entirely on `list_cmd_config`.

Study notes:
- This header marks `list-human.cpp` as a backend module rather than a standalone command parser.

## `sources/lttng-tools/src/bin/lttng/commands/list-mi.cpp`
Purpose: machine-interface/XML backend for `lttng list`, serializing sessions, domains, channels, events, trackers, and memory-usage data using MI writer helpers.

Important symbols/configuration:
- File-global state: `the_writer` and `the_config`.
- XML emit helpers: `mi_write_event`, `mi_write_domain`, `mi_lttng_pseudo_domain`.
- Listing flows split by target: instrumentation points, UST fields, kernel tracepoints/syscalls, channels, sessions, domains.
- Tracker serialization via `write_tracker`, `write_domain_trackers`, and `write_process_attr_values`.
- Session-specific flows: `handle_no_session_name()`, `handle_with_session_name()`, `list_all_session_domains()`, `write_session_rotation_schedules()`.
- Entry point: `list_mi(const list_cmd_config&)`.

Dependencies:
- Same `lttng::cli` snapshot wrappers as the human backend.
- MI writer APIs in `common/mi-lttng.hpp`.
- Raw LTTng types/functions for XML conversion helpers.

Integration role:
- Selected by `cmd_list()` when `lttng_opt_mi` is enabled.
- Mirrors most logical branches of `list-human.cpp`, but emits XML instead of formatted text.

Risks:
- Relies on global mutable state; not reentrant or thread-safe.
- Correctness depends on every open XML element being matched with the right close count; early-return paths are exception-based, so structure is fragile.
- Some behaviors intentionally differ from human mode, e.g. domain/channel/session nesting rules and “pseudo-domain” use for instrumentation-point listing.

Study notes:
- The file is organized around XML nesting discipline.
- Wrapper sets are already sorted/snapshotted, so the MI code is mostly serialization and filtering.

## `sources/lttng-tools/src/bin/lttng/commands/list-mi.hpp`
Purpose: declaration for the machine-interface `list` backend.

Important symbols/configuration:
- `void list_mi(const list_cmd_config& config);`

Dependencies:
- Includes `list-common.hpp`.

Integration role:
- Included by `list.cpp` for MI dispatch.

Risks:
- None beyond backend contract drift with `list_cmd_config`.

Study notes:
- Pairs directly with `list-human.hpp`; `list.cpp` chooses between them.

## `sources/lttng-tools/src/bin/lttng/commands/list-wrappers.hpp`
Purpose: large C++ wrapper layer around raw LTTng listing/query APIs, turning C snapshots and opaque handles into sorted RAII value objects used by list-related commands.

Important symbols/configuration:
- Core comparison helper: `internal::compare_c_string_views`.
- Instrumentation wrappers: `instrumentation_point`, `kernel_tracepoint`, `kernel_syscall`, `tracepoint_field`, `ust_tracepoint`, `java_python_logger`, and their set classes.
- Event-rule wrappers: `event_rule` plus typed views for UST, Java/Python, kprobe, syscall, uprobe; `event_rule_set`.
- Stream/channel wrappers: `data_stream_info`, `data_stream_info_set`, `data_stream_info_sets`, `event_record_channel`, typed channel wrappers, `event_record_channel_set`.
- Tracker wrappers: `process_attr_value`, `process_attr_tracker`.
- Domain/session wrappers: `domain`, typed domain views, `domain_set`, `rotation_schedule`, `rotation_schedule_set`, `snapshot_output`, `session`, `session_list`.
- Most owning wrappers manage raw allocations/handles in destructors and expose STL-style iterators.

Dependencies:
- Raw LTTng control APIs from `lttng/lttng.h` and related headers.
- `common/string-utils/c-string-view.hpp`, `common/make-unique-wrapper.hpp`, `vendor/optional.hpp`.
- External helpers like `get_cmdline_by_pid()`.

Integration role:
- Provides the abstraction layer consumed by `list-human.cpp` and `list-mi.cpp`.
- Encapsulates lifetime, sorting, API calls, and typed accessors so presentation code stays high-level.

Risks:
- Many wrappers expose non-owning views into owned buffers/handles; copying values out of wrapper lifetimes would be dangerous if callers stored raw views.
- Ordering semantics are custom and sometimes partial/equivalence-based (`domain`, `rotation_schedule`); this is acceptable for sets only if “duplicate” cases are intentionally equivalent.
- Exception throwing inside simple-looking accessors means callers must treat getters as fallible.
- `event_rule::operator<` assumes tracepoint comparison through `as_ust_tracepoint()` even for Java/Python tracepoint-like rules; safe only because compared fields come from common base layout.
- `data_stream_info::operator<` orders on optional CPU IDs; behavior depends on `optional` ordering semantics.

Study notes:
- This file is the key to understanding the new list implementation.
- “Snapshot” is the governing model: constructors issue LTTng queries immediately and capture result arrays/handles for later iteration.
- Wrapper classes are intentionally thin adapters around ABI structs, not domain-independent models.

## `sources/lttng-tools/src/bin/lttng/commands/list.cpp`
Purpose: top-level `lttng list` command parser and dispatcher.

Important symbols/configuration:
- Global popt option state: domain flags, `--channel`, `--fields`, `--syscall`, `--no-truncate`, `--mem-usage`, `--style`.
- `make_config()` parses CLI into `list_cmd_config`, validates combinations, and resolves style/memory-usage enums.
- `cmd_list()` chooses backend:
  - MI: `list_mi`
  - human legacy: `list_human_legacy` if `LTTNG_LIST_LEGACY=1`
  - default human: `list_human`

Dependencies:
- `popt`, `list-common.hpp`, both list backends, legacy backend, and common helpers/macros.

Integration role:
- Sole CLI entry point for the listing feature.
- Bridges shell arguments to a backend-neutral configuration struct.

Risks:
- Global option variables are file-static and rely on process-level command invocation model.
- `--syscall` is only checked against `--kernel`; other surprising combinations largely defer to backend behavior.
- Error text for invalid `--style` has an extra closing `)`.

Study notes:
- This file contains policy and routing, not data retrieval.
- The presence of `LTTNG_LIST_LEGACY` shows active migration between old and new human output codepaths.

## `sources/lttng-tools/src/bin/lttng/commands/list_triggers.cpp`
Purpose: implements `lttng list-triggers` in both text and MI modes, including detailed condition/action formatting and error-query reporting.

Important symbols/configuration:
- Arg parsing via `argpar`; supported flags are only `--help` and `--list-options`.
- Condition printers: session consumed size, buffer usage, session rotation, event-rule matches.
- Event-rule printers cover user/kernel tracepoints, JUL/log4j/log4j2/python logging, kernel kprobe/uprobe/syscall.
- Action printers cover notify/start/stop/rotate/snapshot session actions plus rate policies.
- Error-query helpers: `print_error_query_results`, plus trigger/condition/action query callbacks for MI.
- Sorting: `print_sorted_triggers()` filters anonymous triggers and orders named triggers with `qsort`.

Dependencies:
- Trigger, condition, action, event-rule, error-query, and MI APIs from LTTng.
- `common/argpar-utils`, dynamic pointer array, loglevel helpers, and internal type-to-string helpers.

Integration role:
- Separate command from `list`, but conceptually parallel: it introspects daemon-managed state and can serialize it in MI.
- Uses shared MI writer conventions and command help/list-options patterns.

Risks:
- Large number of `LTTNG_ASSERT`/`abort()` branches assume API invariants; malformed or newly extended trigger/action types can terminate the CLI.
- `print_sorted_triggers()` passes `num_triggers` to `qsort` even though anonymous triggers are skipped; sorting size should logically be the filtered count, so this deserves scrutiny.
- Human output mixes `_MSG` incremental printing with `MSG` finalization; format maintenance is delicate.

Study notes:
- This command predates the newer wrapper-heavy `list` rewrite and stays close to raw C APIs.
- Error-query plumbing is a major part of the command’s value, not just cosmetic output.

## `sources/lttng-tools/src/bin/lttng/commands/load.cpp`
Purpose: implements `lttng load`, restoring saved session configurations from disk with optional overrides and MI output.

Important symbols/configuration:
- Global option state: `--input-path`, `--override-url`, `--override-name`, `--force`, `--all`.
- `mi_load_print()` serializes the requested load operation, including overrides.
- `cmd_load()` checks for session daemon availability, resolves session target vs `--all`, creates `lttng_load_session_attr`, canonicalizes input path with `realpath`, applies overrides, and calls `lttng_load_session()`.

Dependencies:
- Raw LTTng load-session APIs, MI writer helpers, session config helper `config_init()`.

Integration role:
- Administrative command for importing saved sessions; updates default session on successful named load.

Risks:
- File-global option variables persist across calls in-process.
- `realpath()` is only applied to `--input-path`; API comment notes absolute paths are required, so user experience depends on this normalization.
- MI output reports requested operation, not post-load discovered session state.

Study notes:
- This command is mostly thin plumbing around `lttng_load_session_attr_*`.
- `--override-name` and `--all` are explicitly incompatible.

## `sources/lttng-tools/src/bin/lttng/commands/metadata.cpp`
Purpose: older dedicated `lttng metadata` command wrapper with subcommands; only visible action here is `regenerate`.

Important symbols/configuration:
- Options: `--session`, `--list-options`, `--list-commands`.
- Action table `actions[] = { "regenerate", metadata_regenerate }`.
- `handle_command()` resolves subcommand and wraps MI action element emission.
- `metadata_regenerate()` calls `lttng_regenerate_metadata(session_name)`.

Dependencies:
- `popt`, MI writer helpers, `get_session_name()` from command infrastructure.

Integration role:
- Command-group frontend around metadata-specific operations, distinct from the more general `regenerate` command.

Risks:
- Overlap with `regenerate.cpp` suggests duplicated functionality and maintenance burden.
- Global `writer`/`session_name` state and manual MI open/close handling are easy to desynchronize.
- `count_arguments()` assumes null-terminated argv slices from popt.

Study notes:
- This file looks like a legacy command family kept for compatibility.
- Compare with `regenerate.cpp`; both expose metadata regeneration, but with different command shapes.

## `sources/lttng-tools/src/bin/lttng/commands/reclaim_memory.cpp`
Purpose: implements `lttng reclaim-memory`, a newer command that asks the session daemon to reclaim user-space channel ring-buffer memory, optionally filtered by age and optionally asynchronous.

Important symbols/configuration:
- Argpar-based `parse_cli_args()` supports `--older-than`, `--userspace`, `--session`, `--all`, `--no-wait`.
- `reclaim_config` holds session, channels, domain, optional age threshold, and wait mode.
- `get_session_channel_names()` enumerates channels for validation/default targeting.
- `execute_reclaim()` starts a reclaim operation per channel via `lttng_reclaim_channel_memory`, optionally waits, then collects reclaimed and pending sub-buffer counts.
- Separate output paths: `run_and_print_human_readable()` and `run_and_print_machine_interface()`.

Dependencies:
- Newer C++ support types from `common/ctl/*`, `common/domain.hpp`, `argpar.hpp`, `fmt`-style formatting via `common/ctl/format.hpp`/`common/format.hpp`.
- Raw reclaim-memory LTTng APIs and MI writer.

Integration role:
- Unlike many older commands, this one uses exception-based CLI validation and typed control wrappers.
- Targets event record channels specifically; integrates with current channel/domain naming model.

Risks:
- Parser error message says one domain must be specified with `--kernel/--userspace`, but only `--userspace` is actually implemented in options.
- If neither `--all` nor explicit channel names are provided, config may target an empty channel set; human output handles this as “No event record channels to reclaim.”
- MI output writes custom element names like `"channels"`/`"channel"` rather than clearly standardized MI constants.

Study notes:
- This file is structurally newer than neighboring commands: typed config, RAII, exceptions, `argpar.hpp`, and explicit domain-class conversion.
- “Immediate” vs “deferred/pending” reclaimed sub-buffers is the core semantic distinction to track.

## `sources/lttng-tools/src/bin/lttng/commands/regenerate.cpp`
Purpose: implements `lttng regenerate` command family with `metadata` and `statedump` subcommands.

Important symbols/configuration:
- Options: `--session`, `--list-options`, `--list-commands`.
- Action table contains `regenerate_metadata` and `regenerate_statedump`.
- `handle_command()` dispatches subcommands and wraps MI action serialization.
- `regenerate_metadata()` calls `lttng_regenerate_metadata(session_name)`.
- `regenerate_statedump()` calls `lttng_regenerate_statedump(session_name)`.

Dependencies:
- `popt`, MI writer helpers, default-session helpers from command infra.

Integration role:
- General regeneration command, partly overlapping the dedicated `metadata` command.
- Uses the same subcommand/action-table pattern as `metadata.cpp`.

Risks:
- Functional duplication with `metadata.cpp` can drift.
- Error handling is inconsistent: `regenerate_statedump()` does not print daemon error strings on failure, unlike metadata path.
- Same global-state/manual-MI concerns as sibling command files.

Study notes:
- This appears to be the more general replacement for the older metadata-specific command structure.
- Useful comparison point for style evolution across the codebase.

## `sources/lttng-tools/src/bin/lttng/commands/remove_trigger.cpp`
Purpose: removes a named trigger, optionally owned by a specific UID, with optional MI serialization of the removed trigger.

Important symbols/configuration:
- Argpar options: `--help`, `--list-options`, `--owner-uid`.
- `assign_string()` enforces single occurrence of string options.
- `cmd_remove_trigger()` parses args, defaults owner UID to `geteuid()`, lists all triggers, finds matching `(name, uid)`, unregisters it, and optionally serializes it with `lttng_trigger_mi_serialize`.

Dependencies:
- LTTng trigger APIs, MI writer, argpar utilities.

Integration role:
- Administrative trigger-management command complementing `list_triggers.cpp`.

Risks:
- If `strtol()` parsing of `--owner-uid` fails, code logs an error but does not immediately exit before continuing.
- Lookup is linear over all triggers; likely acceptable for CLI scale.
- As elsewhere, MI lifecycle is manually managed and coupled to error path correctness.

Study notes:
- Matching semantics are “name + owner uid”, not just name.
- Anonymous triggers are intentionally excluded from lookup/removal by name.

## `sources/lttng-tools/src/bin/lttng/commands/rotate.cpp`
Purpose: implements `lttng rotate`, requesting a session trace-chunk rotation and optionally waiting for completion.

Important symbols/configuration:
- Options: `--no-wait`, `--help`, `--list-options`.
- `rotate_tracing()` calls `lttng_rotate_session`, polls `lttng_rotation_handle_get_state()` unless `--no-wait`, then prints archive location or MI rotation result.
- Uses `DEFAULT_DATA_AVAILABILITY_WAIT_TIME_US` sleep interval while waiting.

Dependencies:
- Rotation APIs, MI writer, sessiond communication constants, `print_trace_archive_location()` helper from command infra.

Integration role:
- Runtime control command for session archival rotation; integrates with both human and MI output styles.

Risks:
- Polling loop is simple and synchronous; slow or stuck rotations keep the CLI blocked unless `--no-wait`.
- Handles `LTTNG_ERR_SESSION_NOT_STARTED` as warning, but many other daemon failures map directly to generic errors.
- Output behavior differs by rotation state; only completed rotations try to resolve archive location.

Study notes:
- The command surface is small; most complexity is in rotation state handling.
- Useful companion to session auto-rotation display logic in `list-human.cpp`/`list-mi.cpp`.

## `sources/lttng-tools/src/bin/lttng/commands/save.cpp`
Purpose: implements `lttng save`, exporting one or all session configurations to an optional output path.

Important symbols/configuration:
- Options: `--all`, `--output-path`, `--force`, `--help`, `--list-options`.
- `mi_save_print()` serializes the requested save target/path.
- `cmd_save()` builds `lttng_save_session_attr`, sets session name / overwrite / output URL, invokes `lttng_save_session`, and prints success summaries.

Dependencies:
- Raw LTTng save-session APIs, MI writer, `popt`.

Integration role:
- Administrative counterpart to `load.cpp`; persists daemon session configuration state.

Risks:
- Global option state and manual MI cleanup follow older command patterns.
- Final return rewrites `ret` as `-command_ret` on command failure; caller expectations depend on this sign convention.
- Success messaging distinguishes all combinations of named/all and path/no-path, but MI output still reflects only the requested inputs.

Study notes:
- Structurally mirrors `load.cpp`.
- The wildcard `*` is used in MI to represent “all sessions”, not a literal session name.
