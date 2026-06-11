## `sources/binutils-gdb/gdb/cli-out.c`
- Purpose: concrete `ui_out` backend for the classic GDB CLI. It renders tables, fields, free text, styled messages, readline completion lists, and terminal progress bars onto a stack of `ui_file` streams.
- Important symbols/config: `cli_ui_out::{do_table_*, do_field_*, do_message, do_redirect, do_progress_*}`, `progress_bars_enabled`, `MIN_CHARS_PER_LINE`, `MAX_CHARS_PER_LINE`, `show_progress_bars_enabled`, `cli_display_match_list`.
- Dependencies: `ui-out` virtual interface, `ui_file` styling/wrapping APIs, `current_ui` interactivity checks, `get_chars_per_line`, `buffered-streams` for `get_unbuffered`, GNU readline hooks (`rl_*`), and command registration via `add_setshow_*`.
- Integration role: this is the CLI presentation layer used by the CLI interpreter; it translates structured output from core GDB subsystems into plain terminal output while preserving optional styling and progress behavior.
- Risks/study notes: output suppression is table-specific and assumes non-recursive table use; `do_redirect(nullptr)` blindly pops `m_streams`; alignment uses `strlen`, so display width is byte-count based rather than terminal cell aware; progress code assumes `m_progress_info.back()` exists after `do_progress_start`; progress bars are intentionally disabled on narrow/non-interactive terminals.

## `sources/binutils-gdb/gdb/cli-out.h`
- Purpose: declaration of `cli_ui_out`, GDB’s CLI-specific `ui_out` implementation.
- Important symbols/config: `m_streams` stream stack, `m_suppress_output`, nested `cli_progress_info` (`pos`, `state`, `last_update`), overrides for all major `ui_out` hooks, `clear_progress_notify`, `cli_display_match_list`.
- Dependencies: inherits from `ui_out`; uses `ui_file`, `ui_file_style`, `progress_update::state`, `LONGEST`/`ULONGEST`, and `std::chrono`/`std::vector`.
- Integration role: defines the contract used by `cli-interp.c` and any CLI-oriented code that needs a `ui_out` instance with table/field/progress semantics.
- Risks/study notes: state is mutable and stack-based, so call ordering matters (`do_progress_start`/`notify`/`end`, `do_redirect` push/pop); `suppress_output()` is protected and minimal, reflecting that suppression is an implementation detail of table emission, not a general filtering API.

## `sources/binutils-gdb/gdb/cli/cli-cmds.c`
- Purpose: main implementation file for many built-in CLI commands (`help`, `quit`, `cd`, `source`, `shell`, `pipe`, `list`, `disassemble`, `alias`, settings introspection helpers, etc.) and for initializing top-level command classes/lists.
- Important symbols/config: global command registries (`cmdlist`, `setlist`, `showlist`, many sublists), `max_user_call_depth`, `source_verbose`, `trace_commands`, `script_ext_mode` with `off/soft/strict`, `user_wants_cli_suppress_notification`, `with_command_1`, `find_and_open_script`, `source_script_from_stream`, `filter_sals`, `value_from_setting`, `shell_internal_fn`.
- Dependencies: broad integration with command decoding/completion, symbol/source/disassembly layers, inferior/process control, expression parsing, option parsing, filesystem helpers, extension-language hooks, TUI, and `current_uiout`.
- Integration role: this is the central CLI command surface tying user-entered command strings to debugger behavior, plus registering convenience functions like `$_gdb_setting`, `$_gdb_setting_str`, and `$_shell`.
- Risks: many commands do manual string parsing with delimiter-sensitive behavior (`with`, `source`, `pipe`, `alias`, `list`, `disassemble`), so edge cases depend heavily on spacing and quoting; shell/pipe features execute external commands and manage exit status portability manually; `with_command_1` must restore settings across exceptions and already carries recovery complexity.
- Study notes: useful clusters are command lifecycle/registration in `INIT_GDB_FILE`, source-loading policy (`script-extension` fallback rules), source listing ambiguity handling via `filter_sals`, and setting-to-value conversion for convenience functions, which exposes GDB settings into expression evaluation.

## `sources/binutils-gdb/gdb/cli/cli-cmds.h`
- Purpose: exported declarations for CLI command registries, selected command entry points, script-opening helpers, and shared `"with"` command logic.
- Important symbols/config: extern command-list globals, `max_user_call_depth`, `source_verbose`, `trace_commands`, `cd_command`, `quit_command`, `source_script`, `find_and_open_script`, `with_command_1`, `with_command_completer_1`, and `open_script`.
- Dependencies: `gdbsupport/filestuff.h` for `gdb_file_up`, `std::optional`, and completion types.
- Integration role: shared interface between the CLI command implementation and other GDB components such as `main.c`, `top.c`, and object-file code needing script lookup/open behavior.
- Risks/study notes: the header exposes a large amount of mutable global command-list state, so initialization order matters across translation units; `open_script` bundles both stream and resolved path, which is important because callers may need the real path rather than the user-typed name.

## `sources/binutils-gdb/gdb/cli/cli-decode.c`
- Purpose: command registration, lookup, aliasing, prefix-command handling, help/apropos generation, completion helpers, and the generic `set/show` command construction machinery.
- Important symbols/config: `cmd_list_element` helpers (`prefixname*`, `command_components`), `add_cmd`/`add_prefix_cmd`/`add_alias_cmd`, `add_setshow_*` templates, `lookup_cmd`, `lookup_cmd_1`, `lookup_cmd_composition`, `deprecated_cmd_warning`, `help_cmd`, `help_list`, `apropos_cmd`, `parse_cli_var_color`, literal tables like `integer_unlimited_literals`.
- Dependencies: `cmd_list_element` definition from `cli-decode.h`, regex support, completion tracker APIs, styling helpers, and the generic `setting` abstraction behind `set/show`.
- Integration role: this is the command-dispatch infrastructure underneath virtually all CLI commands. Other files register commands through these builders; runtime parsing and help/completion all route through this layer.
- Risks: behavior is heavily driven by mutable linked-list structures and prefix/alias relationships, so replacement/deletion logic is subtle; ambiguity handling depends on partial-prefix matching; alias/default-args semantics are intentionally non-cumulative and easy to misunderstand.
- Study notes: the most important architectural seam is the split between command definition (`add_*`) and resolution (`lookup_cmd*`). The templated `add_setshow_*` family is also a core pattern: it standardizes storage, docs, completers, and callbacks for configuration commands.

## `sources/binutils-gdb/gdb/cli/cli-decode.h`
- Purpose: private header for CLI command internals, defining `cmd_list_element` and the helper APIs used to build, decode, and describe commands.
- Important symbols/config: `cmd_types`, `cli_help_line_length`, `cmd_list_element` fields (`func`, `function.simple_func`, `subcommands`, `prefix`, `default_args`, `var`, `enums`, `aliases`, `suppress_notification`, hooks, deprecation flags), plus declarations for help/apropos, color parsing, and `cli_user_command_p`.
- Dependencies: public `command.h`, regex, script/completion infrastructure, intrusive-list support, buildargv support, and the `setting` abstraction via `command.h`-reachable types.
- Integration role: shared internal model for all CLI command nodes; `cli-decode.c` mutates/populates it, and many other CLI modules depend on it when registering commands or attaching context/completers.
- Risks/study notes: `cmd_list_element` mixes ownership flags, callbacks, intrusive alias membership, prefix-tree links, and optional setting metadata in one object, so lifetime rules are nontrivial; command-class “help topics” are represented by `func == nullptr`, which is subtle and affects lookup/help behavior.

## `sources/binutils-gdb/gdb/cli/cli-dump.c`
- Purpose: implements CLI commands for dumping memory/value data to files and restoring file contents back into target memory.
- Important symbols/config: `dump_memory_to_file`, `dump_value_to_file`, `restore_command`, `restore_binary_file`, `restore_one_section`, `scan_expression`, `scan_filename`, `bfd_openr_or_error`, `bfd_openw_or_error`, `dump_context`, and prefix command lists for `dump`, `append`, `srec`, `ihex`, `verilog`, `tekhex`, `binary`.
- Dependencies: CLI command registration/completion, expression evaluation, target memory read/write APIs, BFD object-format APIs, inferior architecture info, file helpers, and `gdb::byte_vector`.
- Integration role: bridges debugger memory/value access with persistent binary/object-file formats, including raw binary and BFD-backed formats such as S-record, Intel HEX, Verilog hex, and TekHex.
- Risks: filename parsing is simplistic and explicitly lacks robust quoted-string handling; large memory ranges are read into memory at once; BFD append mode is unsupported and hard-errors; restore writes warn on target write failure but may already have partially modified memory.
- Study notes: the command hierarchy is built by composing generic prefix commands with per-format handlers; “binary” restore semantics differ from sectioned object restore because offsets/ranges are treated as file-relative byte positions, not section VMAs.

## `sources/binutils-gdb/gdb/cli/cli-interp.c`
- Purpose: implements the CLI interpreter object and shared console-style interpreter behavior for CLI/TUI notification handling.
- Important symbols/config: `cli_interp_base`, concrete `cli_interp`, global `cli_suppress_notification`, `should_print_stop_to_console`, observer callbacks like `on_normal_stop`, `on_user_selected_context_changed`, and interpreter factory registration via `interp_factory_register`.
- Dependencies: interpreter framework (`interp`), CLI output (`cli_ui_out`), command execution, readline setup/teardown, inferior/thread stop state, thread FSM ownership, and event/observable hooks.
- Integration role: connects the generic interpreter framework to CLI-specific input handling and output rendering; it decides when stop/context events should be mirrored to console-style frontends.
- Risks: stop-printing policy is intentionally heuristic and tied to thread FSM ownership, so behavior around async stepping/breakpoints is subtle; `exec` temporarily swaps `current_uiout` and stream targets, making nesting and exception safety important.
- Study notes: `cli_interp_base` is the reusable notification policy layer, while `cli_interp` is the actual interactive console instance that wires readline and command execution to a `cli_ui_out`.

## `sources/binutils-gdb/gdb/cli/cli-interp.h`
- Purpose: declaration of the console-like interpreter base shared by CLI and TUI.
- Important symbols/config: `cli_interp_base` virtual overrides for prompting, command editing support, signal/exit/stop/context-change notifications, and `should_print_stop_to_console`.
- Dependencies: interpreter base class from `interps.h`, plus forward use of `gdb_signal`, `bpstat`, `thread_info`, and selection enums from included/interacting runtime headers.
- Integration role: defines the observer-facing interface implemented in `cli-interp.c` and reused by console-capable interpreters.
- Risks/study notes: the class is intentionally narrow; most behavior lives in the `.c` file. The exported stop-printing helper is part of the policy surface and is likely important when other interpreters decide whether to echo events to a console.

## `sources/binutils-gdb/gdb/cli/cli-logging.c`
- Purpose: implements `set/show logging ...` commands and the `logging_file` wrapper that duplicates or redirects GDB output and debug output to a logfile.
- Important symbols/config: `logging_filename`, `logging_overwrite`, `logging_redirect`, `debug_redirect`, `logging_enabled`, `saved_filename`, `log_file`, `logging_redirect_for_file`, `debug_redirect_for_file`, `handle_redirections`, `set_logging_on/off`, and `logging_file<T>::ordinary_output`.
- Dependencies: CLI command registration, `logging-file.h` template wrapper, `ui_file` abstraction, styled filename output, and standard file-backed `ui_file` implementations.
- Integration role: sits beneath normal output streams so the rest of GDB can write to `gdb_stdout`/debug streams without caring whether output is being copied to or redirected into a logfile.
- Risks: configuration changes while logging is active do not take effect until logging is cycled off/on, by design; state is global and singleton-like; redirect semantics distinguish ordinary and debug output, so mixed-output behavior depends on both redirect flags.
- Study notes: the separation between user-configured flags and `*_for_file` applied flags is deliberate compatibility behavior. Deprecated aliases `set logging on/off` are now wrappers around `set logging enabled on/off` with default args and deprecation metadata.
