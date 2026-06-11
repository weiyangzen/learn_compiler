## `sources/binutils-gdb/gdb/cli/cli-option.c`
- Purpose: implements GDB’s reusable CLI option parser/completer/help generator for commands that accept `-option` style arguments, plus adapters that expose the same options as `set/show` commands.
- Important symbols: `option_value` is a tagged storage union keyed by `option_def.type`; `option_def_and_value` owns parsed values and handles move-only cleanup for heap-allocated string/filename values; `parse_option` is the core parser; `complete_options` and `process_options` are the public driver functions; `build_help` auto-expands `%OPTIONS%`; `add_setshow_cmds_for_options` bridges option metadata into classic command registration.
- Dependencies: heavily depends on `cli-option.h` metadata, `cli-utils.h` token helpers like `check_for_argument`, `skip_spaces`, numeric/enum parsing from `cli-setshow.h`, completion APIs from `command.h`/`completer.h`, and filename/color helpers from other CLI code.
- Integration role: this is the runtime engine behind declarative `option_def` tables. Commands can share one option schema for parsing, tab completion, help text, and `set/show` registration, which keeps CLI behavior consistent.
- Risks: manual union lifetime management is subtle; only string/filename allocate, so move/destructor correctness matters. Boolean parsing deliberately treats missing values and following `-foo` as `on`, which is convenient but can surprise callers. Unknown-option behavior varies by `process_options_mode`, so callers must choose mode carefully.
- Study notes: completion path is interleaved with parsing rather than separate; delimiter handling around `--` is central; `var_color` values are normalized through `approximate(colorsupport())`, so stored style may differ from raw user input.

## `sources/binutils-gdb/gdb/cli/cli-option.h`
- Purpose: declares the type-erased option-definition framework used by `cli-option.c`.
- Important symbols: `option_def` stores common metadata and typed accessor union `var_address`; template wrappers like `boolean_option_def`, `flag_option_def`, `uinteger_option_def`, `enum_option_def`, `string_option_def`, `filename_option_def`, and `color_option_def` provide type-safe construction; `option_def_group` pairs an option array with a context pointer; `process_options_mode` defines parse policy.
- Dependencies: uses `var_types`, `literal_def`, `show_value_ftype`, and `command_class` from `command.h`, plus `array_view`, `completion_tracker`, and `ui_file_style::color`.
- Integration role: lets callers declare option tables as static typed objects while runtime code consumes them through the uniform `option_def` interface.
- Risks: `erased_get_var_address` plus function-pointer casting is intentionally type-erased; correctness relies on constructing instances through the provided wrappers. `option_def` subclasses must remain layout-compatible because arrays are passed as `option_def`.
- Study notes: `flag_option_def` is just `var_boolean` with `have_argument = false`; `detail::return_self` enables contextless flag definitions where the context is the boolean itself.

## `sources/binutils-gdb/gdb/cli/cli-script.c`
- Purpose: implements CLI scripting/control-flow features such as `if`, `while`, `commands`, `define`, `document`, `python`, `guile`, and command-list execution/printing.
- Important symbols: `command_nest_depth` and `print_command_trace` drive `set trace-commands` style output; `user_args` plus `user_args_stack` implement `$argN`/`$argc` substitution for user-defined commands; `process_next_line` parses control-structure syntax into `command_line` nodes; `recurse_read_control_structure` builds nested command trees; `execute_control_command_1` executes each control node.
- Dependencies: ties into command parsing/registration (`cli-decode.h`, `command.h`), expression evaluation (`parse_expression`, `value_true`), interpreter switching (`interps.h`), extension-language execution (`python`, `guile`, compile), UI/prompt handling, and hook execution.
- Integration role: this is the execution engine for nontrivial CLI macros and breakpoint command lists. It turns interactive or sourced text into `command_line` trees and later interprets them with correct nesting, tracing, and argument substitution.
- Risks: recursion depth is guarded for reading (`control_level >= 254`) and user-command calls (`max_user_call_depth`), but deeply nested or recursive definitions still fail at runtime. `user_args::insert_args` does raw textual substitution, so quoting semantics depend on caller text. Compile-scope equality later relies on raw pointers.
- Study notes: Python/compile bodies intentionally preserve indentation/spacing differently from normal CLI commands; `while-stepping` stores its full original line to preserve frontend-visible text; MI execution temporarily swaps to console `ui_out`.

## `sources/binutils-gdb/gdb/cli/cli-script.h`
- Purpose: declares the command-scripting data model and public entry points.
- Important symbols: `misc_command_type` and `command_control_type` enumerate parse/execution node kinds; `command_line` is the linked/nested AST node with `body_list_0`/`body_list_1` for compound statements and `control_u.compile` for compile-specific state; `counted_command_line` and `command_line_up` give shared/unique ownership; `command_lines_deleter` routes deletion through `free_command_lines`.
- Dependencies: includes compile-scope enums, `function_view`, and shared ownership utilities; execution APIs depend on `ui_out`, `cmd_list_element`, and the broader CLI engine.
- Integration role: provides the stable interface used by breakpoint code, top-level CLI, and script readers/executors to pass around parsed command trees.
- Risks: `command_line` destruction frees `line` with `xfree`, so all stored lines must come from compatible allocators. Shared ownership of nested command lists makes aliasing intentional; mutation while executing needs care.
- Study notes: `commands_equal` is explicitly conservative for compile commands because `scope_data` is just a `void *`; a `false` result can mean “possibly changed,” not proven difference.

## `sources/binutils-gdb/gdb/cli/cli-setshow.c`
- Purpose: implements generic `set`/`show` command behavior for GDB settings across booleans, integers, enums, strings, filenames, colors, and auto booleans.
- Important symbols: `parse_cli_boolean_value`, `parse_cli_var_integer`, and `parse_cli_var_enum` are shared parsing helpers used both by `set/show` and the option framework; `do_set_command` updates a `setting`, invokes callbacks, and notifies interpreters; `get_setshow_command_value_string` serializes a setting back to user-visible text; `cmd_show_list` recursively prints grouped show commands.
- Dependencies: uses `setting`/`var_types`/`literal_def` from `command.h`, numeric parsing from `cli-utils.h`, color parsing helpers, interpreter notifications from `interps.h`, and UI output formatting/styling.
- Integration role: centralizes almost all stateful CLI parameter mutation and reporting, so higher-level command registration helpers only need to attach metadata and backing storage.
- Risks: string parsing differs by type (`var_string` interprets escapes, `var_string_noescape` does not, filename variants trim/expand), so choosing the wrong `var_type` changes semantics materially. `do_set_command` reconstructs full setting names by walking prefix links; this assumes correct prefix wiring.
- Study notes: extra numeric literals are dual-purpose: accepted input aliases and preferred display strings. Observer notification is suppressed for maintenance/obscure classes via `notify_command_param_changed_p`.

## `sources/binutils-gdb/gdb/cli/cli-setshow.h`
- Purpose: public declarations for `set/show` parsing and execution helpers.
- Important symbols: overloads of `parse_cli_boolean_value`, `parse_cli_var_integer`, `parse_cli_var_enum`, plus `do_set_command`, `do_show_command`, `get_setshow_command_value_string`, and `cmd_show_list`.
- Dependencies: relies on `var_types`, `literal_def`, `LONGEST`, `setting`, and `cmd_list_element`.
- Integration role: consumed by general CLI code and by the option parser so both pathways use identical boolean/integer/enum semantics.
- Risks: `parse_cli_var_integer` behavior depends on `expression`; callers parsing mixed option streams must not enable expression parsing unless the rest of the line is meant to belong to the expression.
- Study notes: the header comments document a key design point: command-option parsing cannot safely use full expression parsing because later tokens may be other options or operands.

## `sources/binutils-gdb/gdb/cli/cli-style.c`
- Purpose: implements CLI styling state, style-specific `set/show` subcommands, terminal/environment gating, and emoji-prefixed warning/error decoration.
- Important symbols: global toggles `cli_styling`, `source_styling`, `disassembler_styling`, `emoji_styling`; `cli_style_option` methods convert stored foreground/background/intensity into `ui_file_style` and register `set/show` trees; `disable_styling_from_environment`, `term_cli_styling`, `emojis_ok`, `print_warning_prefix`, and `print_error_prefix` provide runtime policy.
- Dependencies: built atop `cli-setshow` registration helpers, command registration APIs, `observable` notifications, `source-cache`, and charset detection (`host_charset`).
- Integration role: this file defines the user-facing `set style ...` command hierarchy and the globally shared style objects (`file_name_style`, `command_style`, etc.) that other subsystems use when printing styled text.
- Risks: environment suppression and explicit user toggles interact; once `disable_cli_styling()` is called, callers must not assume styles are active. Emoji behavior is heuristic in `AUTO_BOOLEAN_AUTO` mode and tied to UTF-8 host charset, not terminal feature probing beyond that.
- Study notes: `cli_style_option::changed` gives per-style observability; disassembler “address” and “symbol” are aliases to the general address/function styles, so changes share state rather than copy it.

## `sources/binutils-gdb/gdb/cli/cli-style.h`
- Purpose: declares the CLI styling API and exported style objects.
- Important symbols: `cli_style_option` encapsulates a named style with observable changes and command-registration support; exported globals include `file_name_style`, `function_name_style`, `address_style`, `command_style`, disassembler styles, TUI border styles, and `line_number_style`; `scoped_disable_styling` temporarily suppresses styling without changing user settings.
- Dependencies: requires `ui-file.h`, `command.h`, and `observable.h`.
- Integration role: lets unrelated modules depend only on the style interface and shared style singletons instead of knowing about the style command tree implementation.
- Risks: `cli_style_option::name()` returns mutable raw `const char *` storage owned elsewhere; command lists stored inside each style object are initialized only after `add_setshow_commands`.
- Study notes: style objects expose both `set_list()` and `show_list()` so other code can register aliases or nested subcommands under an existing style subtree.

## `sources/binutils-gdb/gdb/cli/cli-utils.c`
- Purpose: provides low-level CLI parsing/utilities for numbers, ranges, option-token matching, argument extraction, whitespace trimming, and standardized error/help text.
- Important symbols: `get_ulongest`, `get_number_trailer`, `get_number`; `number_or_range_parser` implements incremental `N` and `N-M` parsing with awareness of `-option` ambiguity; `report_unrecognized_option_error` emits styled help guidance; `extract_arg` and `check_for_argument` are used widely by option/scripting code; `validate_flags_qcs` checks mutually exclusive `-c/-s`.
- Dependencies: uses convenience-variable and history lookups from value/internals, command styling, UI output, and common string helpers like `skip_spaces`.
- Integration role: shared tokenization/parsing substrate for many CLI commands, especially anything that accepts numeric selectors or basic option words.
- Risks: `get_number_trailer` returns `0` for several parse failures instead of always throwing, so callers must treat zero carefully. Range parsing intentionally refuses some `-` forms when they look like options; commands relying on negative numbers need the documented special handling.
- Study notes: `get_ulongest` throws on malformed input while `get_number_trailer` is more permissive/legacy-oriented; this split explains why newer code prefers the former.

## `sources/binutils-gdb/gdb/cli/cli-utils.h`
- Purpose: declares the generic CLI utility helpers and the `number_or_range_parser` class.
- Important symbols: parsing functions for integers and trailers, `report_unrecognized_option_error`, `info_print_args_help`, `number_or_range_parser`, `number_is_in_list`, `remove_trailing_whitespace`, `extract_arg`, `check_for_argument`, and `qcs_flags`.
- Dependencies: pulls in `completer.h` and forward-declares `cmd_list_element`; relies on `LONGEST`/`ULONGEST` and common GDB helpers transitively.
- Integration role: common header used across CLI command implementations to avoid duplicated token parsing logic.
- Risks: comments make clear that empty number lists mean “all numbers,” which is convenient but can be surprising if a caller expects “none.” `check_for_argument` only matches whole argument tokens, not prefixes.
- Study notes: `number_or_range_parser::skip_range()` is a useful control surface for callers that want to recognize but not enumerate full ranges.

## `sources/binutils-gdb/gdb/coff-pe-read.c`
- Purpose: fallback PE/COFF export-table reader that creates minimal symbols from DLL exports when richer debug symbols are absent.
- Important symbols: `read_pe_exported_syms` is the main entry point; `read_pe_section_data` tracks RVA ranges, loaded offsets, symbol types, and BFD section indices; `add_pe_exported_sym` records ordinary exports; `add_pe_forwarded_sym` resolves forwarded exports via existing minimal symbols; `pe_text_section_offset` extracts `.text` RVA alignment info; `debug_coff_pe_read` controls diagnostics.
- Dependencies: uses raw BFD I/O, PE/COFF layout knowledge from `coff/internal.h`, minimal-symbol APIs, program-space lookup, and `add_setshow_zuinteger_cmd` for debug command registration.
- Integration role: supplements `coffread.c` on PE binaries, especially stripped DLLs, by producing at least export-level symbol names in GDB’s minimal symbol table.
- Risks: PE parsing is manual and offset-based, with architecture allowlists (`pe-i386`, `pe-x86-64`, aarch64, ARM WinCE); unsupported or slightly variant targets are skipped. Forwarded-symbol resolution depends on already-loaded target DLL symbols and may silently fail except for debug logs. Some generated symbols can point outside the current objfile’s sections by design.
- Study notes: exported names are recorded twice, both bare and `DLL!name`, matching WinDbg-style qualification. Name truncation removes the final file-extension suffix before qualification.

## `sources/binutils-gdb/gdb/coff-pe-read.h`
- Purpose: public interface for the PE export-table fallback reader.
- Important symbols: `read_pe_exported_syms` and `pe_text_section_offset`.
- Dependencies: forward-declares `minimal_symbol_reader`, `objfile`, and `bfd`; relies on `CORE_ADDR`.
- Integration role: used by COFF symbol reading to populate minimal symbols from PE exports and to query `.text` offsets when needed.
- Risks: header exposes only high-level entry points; all PE-format assumptions live in the implementation, so callers must treat this as PE-specific, not generic COFF support.
- Study notes: comment documents the fixed default `.text` offset fallback of `0x1000`, which matters when the parser cannot find the real section.

## `sources/binutils-gdb/gdb/coffread.c`
- Purpose: registers and implements GDB’s COFF symbol-file reader, mainly producing minimal symbols and deferring richer debug info to DWARF/separate debug files when present.
- Important symbols: `coff_reader` owns read state; `symfile_read` orchestrates string-table setup, symbol scanning, PE detection, and fallback debug-file logic; `symtab_read` iterates raw COFF symbols and records minimal symbols; `read_one_sym` reads/swaps one symbol plus aux entries; `record_minimal_symbol` filters TDESC/import-fixup noise; `coff_sym_fns` registers the reader with `add_symtab_fns`.
- Dependencies: depends on BFD COFF internals (`coff_data`, `bfd_coff_swap_sym_in`), symbol-table/minimal-symbol APIs, DWARF initialization, PE export fallback (`coff-pe-read.h`), gdbarch hooks, and CLI styling for filenames in errors.
- Integration role: this is the object-file loader path for `bfd_target_coff_flavour`. It populates enough symbol info for symbolic addresses/backtraces, then attempts DWARF or separate debug files for richer data.
- Risks: implementation reads BFD-private data directly, called out by comments as a FIXME. PE handling is special-cased because symbol values are section-relative there; mistakes in `c_sclass` coverage could mis-relocate symbols. `getsymname` uses a static buffer for short names, so it is not reentrant/thread-safe on its own.
- Study notes: when PE has no COFF symbols, `read_minsyms` falls back to export-table reading. After installing PE minsyms, `_imp_`/`__imp_` data symbols are used to retag matching text symbols as `mst_solib_trampoline`.

## `sources/binutils-gdb/gdb/command.h`
- Purpose: central public header for defining GDB commands, settings, completion, repetition behavior, and set/show registration.
- Important symbols: `command_class` and `var_types` classify commands/settings; `literal_def` describes accepted numeric aliases like `unlimited`; `setting` is the type-erased getter/setter wrapper used by set/show infrastructure; `cmd_list_element` APIs (`add_cmd`, `add_prefix_cmd`, `lookup_cmd*`, `set_cmd_completer`, `execute_cmd_pre_hook/post_hook`) define command-tree mechanics; the many `add_setshow_*_cmd` overloads are the main registration surface.
- Dependencies: uses `scoped_restore`, `ui_file_style::color`, `completion_tracker`, `auto_boolean`, and other core CLI types.
- Integration role: this is the glue header connecting command registration, setting storage, completion, scripting hooks, and CLI help. Most files in this subset depend on it either directly or through helpers.
- Risks: `setting` uses erased function pointers and `void *` backing storage; safety depends on matching `var_types` and template instantiations correctly. Many APIs return raw `cmd_list_element *` and expect command lists/prefix links to remain valid globally.
- Study notes: `setting::set` reports whether the effective value changed by comparing old vs new after any setter callback, which supports change notifications. The overload set for `add_setshow_*` supports both direct variable storage and custom getter/setter-backed settings.
