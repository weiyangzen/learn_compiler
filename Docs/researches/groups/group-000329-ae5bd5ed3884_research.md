## `sources/binutils-gdb/gdb/mep-tdep.c`
- Purpose: MeP target-dependent `gdbarch` implementation for GDB. It defines register layout, pseudo-register behavior, disassembly hookup, prologue analysis, frame unwinding, return-value ABI, dummy calls, and architecture initialization for Toshiba MeP’s configurable core/coprocessor model.
- Important symbols/config: `mep_gdbarch_tdep` stores `cpu_desc` and ELF-selected `me_module`; `mep_config_map`/CGEN tables drive module-specific register naming and capabilities; large `enum` fixes raw/pseudo register numbers as protocol ABI; `mep_csr_registers` defines writable CSR bitmasks; `MEP_OPT_*` mirrors `$OPT` bits.
- Dependencies: heavy on GDB arch/frame/regcache APIs plus CGEN/libopcodes (`mep-desc.h`, `mep-opc.h`, `cgen/bitset.h`) and ELF MeP flags (`elf/mep.h`). Uses live target registers when available and falls back to ELF-selected module state otherwise.
- Integration role: registered via `INIT_GDB_FILE (mep_tdep)` and `gdbarch_register (bfd_arch_mep, mep_gdbarch_init)`. It is the binding layer between generic GDB mechanisms and MeP-specific ABI/instruction semantics.
- Risks: dynamic register visibility depends on current module/options, so behavior changes between file-only and live-target contexts; prologue analysis is intentionally conservative and stops on unknown instructions/VLIW ambiguity; `opt_from_option_mask` visibly duplicates the DIV mapping entry, which is harmless if redundant but worth checking; raw-to-pseudo mapping for coprocessor regs always prefers 64-bit pseudo regs, which is deliberate but subtle.
- Study notes: the core flow is `current_me_module/current_options` -> register-name/type decisions -> pseudo register read/write -> `mep_get_insn` + `mep_analyze_prologue` -> frame unwinder. This file is the main reference for MeP ABI assumptions inside GDB.

## `sources/binutils-gdb/gdb/mi/mi-cmd-break.c`
- Purpose: implements MI breakpoint/watchpoint/dprintf commands and related helpers.
- Important symbols/config: `setup_breakpoint_reporting` temporarily enables MI breakpoint-created notifications; `mi_cmd_break_insert_1` is the main parser/dispatcher for `-break-insert` and `-dprintf-insert`; `mi_argv_to_format` escapes dprintf format strings; `mi_cmd_break_condition`, `mi_cmd_break_passcount`, `mi_cmd_break_watch`, and `mi_cmd_break_commands` implement other breakpoint-facing MI operations.
- Dependencies: `breakpoint.h`, `location.h`, `linespec.h`, `tracepoint.h`, `mi-getopt.h`, `observable.h`; creation flows through `create_breakpoint`, `set_breakpoint_condition`, `watch_command_wrapper`, `breakpoint_set_commands`.
- Integration role: supplies the MI-side command handlers that `mi-cmds.c` registers under names like `break-insert`, `dprintf-insert`, `break-watch`, etc.
- Risks: comment notes MI output may be invalid if one command creates multiple breakpoints; parsing mixes traditional location strings and explicit location specs, so callers must obey option constraints; thread/thread-group ids are validated early, but location parsing errors surface late from generic GDB parsers.
- Study notes: useful entrypoint for understanding how MI translates command-line style options into core breakpoint APIs while keeping MI notification output coherent.

## `sources/binutils-gdb/gdb/mi/mi-cmd-break.h`
- Purpose: tiny header exposing breakpoint-reporting setup for MI command code.
- Important symbols/config: `setup_breakpoint_reporting()` returns `scoped_restore_tmpl<int>`, so notification enablement is RAII-scoped.
- Dependencies: only `gdbsupport/scoped_restore.h`.
- Integration role: shared by breakpoint and catchpoint MI command implementations to emit newly created breakpoint records consistently.
- Risks: none in the header itself; semantics depend entirely on the implementation in `mi-cmd-break.c`.
- Study notes: this is an intentionally narrow interface to avoid duplicating observer setup logic.

## `sources/binutils-gdb/gdb/mi/mi-cmd-catch.c`
- Purpose: implements MI catchpoint commands for Ada exceptions/asserts/handlers, shared-library load/unload, and generic exception events (`throw`, `rethrow`, `catch`).
- Important symbols/config: per-command parsers (`mi_cmd_catch_assert`, `mi_cmd_catch_exception`, `mi_cmd_catch_handlers`, `mi_cmd_catch_load`, `mi_cmd_catch_unload`); common helpers `mi_catch_load_unload` and `mi_cmd_catch_exception_event`.
- Dependencies: Ada-specific core APIs (`ada-lang.h`), breakpoint/catchpoint creation APIs (`create_ada_exception_catchpoint`, `add_solib_catchpoint`, `catch_exception_event`), and shared breakpoint reporting via `setup_breakpoint_reporting`.
- Integration role: MI façade over several distinct GDB catchpoint subsystems.
- Risks: some commands intentionally reject trailing positional args; `-catch-exception` enforces `-e` and `-u` mutual exclusion; unlike `break-insert`, generic exception-event handler does not reject extra non-option args in this file, so semantics rely on lower layers and option parsing discipline.
- Study notes: good example of MI handlers that are thin wrappers over specialized debugger subsystems rather than general location parsing.

## `sources/binutils-gdb/gdb/mi/mi-cmd-disas.c`
- Purpose: implements `-data-disassemble`.
- Important symbols/config: mutually exclusive input forms are `(file,line[,count])`, `(start,end)`, or `(addr)`; old numeric `mode` 0-5 maps to `gdb_disassembly_flags`; new `--opcodes` and `--source` selectively override mode-0 defaults.
- Dependencies: symbol lookup and PC-range helpers (`lookup_symtab`, `find_pc_for_line`, `find_pc_partial_function`), address evaluation, `gdb_disassembly`.
- Integration role: converts MI’s legacy/modern argument styles into the generic disassembly engine and MI UI output.
- Risks: `--opcodes`/`--source` are only accepted with mode 0; filename/line form disassembles the containing function, not an arbitrary line range; argument validation is strict and easy to trip with mixed forms.
- Study notes: this file captures the compatibility burden of MI disassembly: old mode integers remain first-class, but newer flags partially supersede them.

## `sources/binutils-gdb/gdb/mi/mi-cmd-env.c`
- Purpose: implements MI environment and inferior-tty commands.
- Important symbols/config: `orig_path` caches startup `PATH` for reset; `env_execute_cli_command` preserves old behavior for some commands by delegating to CLI; `mi_cmd_env_path` and `mi_cmd_env_dir` prepend paths, optionally resetting first; `mi_cmd_inferior_tty_set/show` manage inferior TTY.
- Dependencies: inferior environment API, `add_path`, source-path globals, CLI `execute_command`.
- Integration role: MI wrapper around process environment/source-path/working-directory state.
- Risks: `orig_path` is process-global and captured at init, not per inferior; path manipulation prepends in reverse loop order so input ordering matters; some behavior still relies on CLI command execution instead of pure MI-native logic.
- Study notes: this file shows where MI intentionally reuses CLI semantics rather than reimplementing them.

## `sources/binutils-gdb/gdb/mi/mi-cmd-file.c`
- Purpose: implements MI file/source/shared-library introspection commands.
- Important symbols/config: `mi_cmd_file_list_exec_source_file`, `mi_cmd_file_list_exec_source_files`, `mi_cmd_file_list_shared_libraries`; supports regex filtering and optional grouping by objfile for source files.
- Dependencies: source/symtab/progspace/solib APIs, `info_sources_worker`, `mi_output_solib_attribs`.
- Integration role: emits structured MI views over current execution source location, known source files, and current shared-library list.
- Risks: current source file command errors if no symtab is available; shared-library regex validation uses legacy `re_comp/re_exec` globals; source-file filtering behavior depends on `info_sources_filter` matching mode.
- Study notes: source-file listing is delegated almost entirely to core worker code, while MI just parses flags and shapes the output.

## `sources/binutils-gdb/gdb/mi/mi-cmd-info.c`
- Purpose: implements small MI information commands for Ada exceptions, MI command existence, and OS data.
- Important symbols/config: `mi_cmd_info_ada_exceptions`, `mi_cmd_info_gdb_mi_command`, `mi_cmd_info_os`.
- Dependencies: Ada exception enumeration, MI command lookup, `info_osdata`.
- Integration role: lightweight MI query layer for existing subsystems.
- Risks: minimal; `-info-gdb-mi-command` only reports existence, not metadata/capabilities.
- Study notes: `mi_cmd_lookup` is the bridge from MI command name strings to the runtime command registry.

## `sources/binutils-gdb/gdb/mi/mi-cmd-stack.c`
- Purpose: implements MI stack, locals, arguments, variables, frame-selection, and frame-filter control commands.
- Important symbols/config: global `frame_filters`; command handlers `mi_cmd_stack_list_frames`, `mi_cmd_stack_info_depth`, `mi_cmd_stack_list_locals`, `mi_cmd_stack_list_args`, `mi_cmd_stack_list_variables`, `mi_cmd_stack_select_frame`, `mi_cmd_stack_info_frame`; helpers `list_args_or_locals`, `list_arg_or_local`, `parse_frame_specification`.
- Dependencies: frame APIs, symbol/block iteration, Python/extension frame filters, value printing, MI print-value parsing.
- Integration role: central MI stack presentation layer, with optional delegation to external language frame filters and fallback to built-in walkers/printers.
- Risks: command semantics are subtle around `--no-frame-filters`, `--skip-unavailable`, and `PRINT_VALUES`; `parse_frame_specification` treats an expression first as a level, then as an address for backward compatibility, which is surprising; unavailable/scalar-partial-value logic is nuanced.
- Study notes: the file cleanly separates frame traversal from per-symbol formatting, and is a good reference for how MI chooses between raw/internal stack views and extension-driven filtered views.

## `sources/binutils-gdb/gdb/mi/mi-cmd-target.c`
- Purpose: implements MI remote file transfer/delete commands.
- Important symbols/config: `mi_cmd_target_file_get`, `mi_cmd_target_file_put`, `mi_cmd_target_file_delete`.
- Dependencies: `remote.h` functions `remote_file_get`, `remote_file_put`, `remote_file_delete`; `mi_getopt` is only used here to reject options and enforce exact positional arity.
- Integration role: thin MI command layer over remote target filesystem operations.
- Risks: no extra validation beyond arity; all semantics/errors come from remote target support.
- Study notes: these handlers are intentionally minimal wrappers.

## `sources/binutils-gdb/gdb/mi/mi-cmd-var.c`
- Purpose: implements MI varobj commands: create/delete, formatting, evaluation, updates, child listing, attributes, visualizers, freezing, assignment, and update ranges.
- Important symbols/config: `print_varobj`, `mi_print_value_p`, `mi_simple_type_p`, `varobj_update_one`; command handlers cover the whole varobj API surface (`mi_cmd_var_create`, `mi_cmd_var_update`, etc.).
- Dependencies: varobj subsystem, MI print parsing, thread/inferior state, UI output, language/value printing.
- Integration role: primary MI stateful variable-inspection interface used by frontends for expandable watches.
- Risks: semantics depend on thread stopped/running state for updates; `-var-update` has special `*`/`@` handling and implicit child recursion; display of values/types varies with `PRINT_*` and dynamic varobjs; assignment suppresses memory-change notifications intentionally.
- Study notes: `varobj_update_one` is the most important path to study because it shapes frontend refresh behavior, including `in_scope`, type changes, new children, and `has_more`.

## `sources/binutils-gdb/gdb/mi/mi-cmds.c`
- Purpose: runtime MI command registry and dispatch support.
- Important symbols/config: global `mi_cmd_table`; concrete command classes `mi_command_mi` and `mi_command_cli`; registry helpers `insert_mi_cmd_entry`, `remove_mi_cmd_entry`, `remove_mi_cmd_entries`; `add_builtin_mi_commands()` populates the full built-in MI command set.
- Dependencies: `mi_parse`, `mi_execute_cli_command`, unordered string map, notification suppression flags from `mi-main.h`.
- Integration role: this is the registration hub that binds MI command names to implementations and classifies commands as native-MI versus CLI-backed.
- Risks: many commands still route through CLI shims, so MI behavior can inherit CLI parsing/output quirks; `preserve_user_selected_context` relies on a convention tying context changes to notification-suppression pointers.
- Study notes: the command-table population list is the authoritative inventory of built-in MI operations visible in this subset.

## `sources/binutils-gdb/gdb/mi/mi-cmds.h`
- Purpose: public MI command registry/dispatch declarations plus per-command prototypes.
- Important symbols/config: `print_values` enum; `mi_cmd_argv_ftype`; abstract base `mi_command`; registry APIs; `mi_simple_type_p`.
- Dependencies: `function-view`, `scoped_restore`, `mi-main.h`.
- Integration role: common contract between MI command implementations, parser/dispatcher code, and external extensions that may register/remove MI commands.
- Risks: the header exposes many command prototypes, so it is a central compile-time dependency; `mi_command::preserve_user_selected_context` encodes policy in terms of a specific suppression pointer comparison, which is clever but non-obvious.
- Study notes: useful map of the MI surface area present in this build.

## `sources/binutils-gdb/gdb/mi/mi-common.c`
- Purpose: string mapping for MI async stop/resume reason enums.
- Important symbols/config: `async_reason_string_lookup[]`, `async_reason_lookup`.
- Dependencies: corresponding enum from `mi-common.h`.
- Integration role: canonical translation from internal `async_reply_reason` values to MI protocol strings.
- Risks: table order must exactly match enum order; `static_assert` guards this.
- Study notes: tiny but protocol-relevant; changes here affect emitted MI async records.

## `sources/binutils-gdb/gdb/mi/mi-common.h`
- Purpose: defines `async_reply_reason` enum used in MI async notifications.
- Important symbols/config: enumerators for breakpoint/watchpoint/exit/signal/solib/fork/syscall/exec/no-history reasons; `EXEC_ASYNC_LAST` sentinel.
- Dependencies: none in this header.
- Integration role: shared protocol enum between stop-event producers and stringification code.
- Risks: comment explicitly notes documentation sync requirement (`gdb.texinfo`) when editing.
- Study notes: stable protocol-facing enum, not just an internal convenience.

## `sources/binutils-gdb/gdb/mi/mi-console.c`
- Purpose: implements `mi_console_file`, a buffered `ui_file` wrapper that emits MI console/log/target/event records with prefixes and quoting.
- Important symbols/config: constructor stores raw stream/prefix/quote char; `write` buffers until newline appears; `write_async_safe` emits an immediate prefixed/quoted line; `flush` serializes buffered text into one MI packet.
- Dependencies: `ui_file`/`string_file` behavior from surrounding GDB infrastructure.
- Integration role: foundation for MI `~`, `&`, `@`, and `=` output channels used by the interpreter.
- Risks: newline-driven flushing means packetization depends on input chunks; quoting behavior differs depending on whether `m_quote` is set.
- Study notes: central to understanding why normal console output becomes MI-record output rather than raw text.

## `sources/binutils-gdb/gdb/mi/mi-console.h`
- Purpose: declares `mi_console_file`.
- Important symbols/config: members `m_raw`, `m_buffer`, `m_prefix`, `m_quote`; overrides `flush`, `write`, `write_async_safe`.
- Dependencies: `ui_file` base class and `string_file`.
- Integration role: reusable MI output stream abstraction consumed by `mi-interp.c`.
- Risks: none in declaration; behavior is in the `.c`.
- Study notes: concise API, but protocol formatting policy lives in the implementation.

## `sources/binutils-gdb/gdb/mi/mi-getopt.c`
- Purpose: MI-specific option parser with simpler semantics than libc `getopt`.
- Important symbols/config: internal `mi_getopt_1`; public `mi_getopt`, `mi_getopt_allow_unknown`, `mi_valid_noargs`.
- Dependencies: `mi-getopt.h`, generic GDB error/internal_error helpers.
- Integration role: nearly every MI command handler uses this for `-name` style option parsing and `--` handling.
- Risks: only exact option-name matches are recognized; unknown-option handling is split between hard-error and silent-stop variants; `mi_valid_noargs` allows `--` then trailing args as “valid”, which is intentional compatibility behavior.
- Study notes: understanding `oind`/`oarg` flow here makes the command parsers in the rest of `gdb/mi` much easier to read.

## `sources/binutils-gdb/gdb/mi/mi-getopt.h`
- Purpose: declares the MI option-parser interface and `mi_opt` descriptor format.
- Important symbols/config: `struct mi_opt { name, index, arg_p; }`; parser function declarations; documentation for `--` handling and no-arg validation.
- Dependencies: none beyond standard GDB headers included elsewhere.
- Integration role: common parsing contract for MI command files.
- Risks: comments describe behavior that some commands rely on for backward compatibility, so semantic changes here would ripple broadly.
- Study notes: this header is the best concise spec for MI option parsing rules in this subset.

## `sources/binutils-gdb/gdb/mi/mi-interp.c`
- Purpose: implements the MI interpreter, its output channels, command execution wrapper, prompt behavior, and a large set of observer callbacks that emit MI async notifications.
- Important symbols/config: `mi_interp::do_init/resume/suspend/exec/pre_command_loop`; `mi_execute_command_wrapper`; notification suppression struct `mi_suppress_notification`; event emitters for threads, inferiors, stop reasons, running state, breakpoints, solibs, memory changes, parameters, traceframes, TSVs, and selected-context changes.
- Dependencies: interpreter framework, UI/output system, observer hooks, run control, inferior/thread/solib/tracepoint subsystems, MI command dispatcher, `mi_console_file`, `mi-common`.
- Integration role: this is the runtime MI frontend implementation. It bridges core GDB events/state transitions to protocol-compliant MI records on stdout/event channels.
- Risks: observer-driven output is highly stateful; correct suppression via `mi_suppress_notification` is critical to avoid duplicate/spurious frontend events; some backward-compatibility behavior is explicitly preserved (`^running`, prompt timing, “all” thread-id behavior), making the logic more complex.
- Study notes: if studying MI end-to-end, pair this file with `mi-cmds.c`: commands enter through the registry, and asynchronous state changes exit through these interpreter hooks.

## `sources/binutils-gdb/gdb/mi/mi-interp.h`
- Purpose: declares the `mi_interp` interpreter class and helper APIs.
- Important symbols/config: `mi_interp` overrides the interpreter lifecycle/event methods; exposes `event_channel`, `raw_stdout`, `mi_uiout`, `cli_uiout`, `running_result_record_printed`, `mi_proceeded`, `current_token`; declares `mi_output_solib_attribs` and `as_mi_interp`.
- Dependencies: `interps.h` and forward declarations for MI-specific stream types.
- Integration role: public interface for MI interpreter instances and their event/output responsibilities.
- Risks: several mutable fields are part of interpreter control flow, so consumers must respect initialization order established in `do_init`.
- Study notes: small surface, but it summarizes the responsibilities the `.c` file fills in.
